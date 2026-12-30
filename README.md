// ==========================================
// GOOGLE APPS SCRIPT (Code.gs) - PR.SOCIAL CONTROLLER (v3 - High Concurrency)
// ==========================================

const TIMEZONE = 'Asia/Dhaka'; // Bangladesh Time (12-Hour Format + Daily Row Merge)

function ensureSetup(ss) {
  const cache = CacheService.getScriptCache();
  let usersSheet = ss.getSheetByName('Users');
  let earnSheet = ss.getSheetByName('DailyEarnings');

  if (usersSheet && earnSheet && cache.get('pr_setup_ok') === '1') {
    return { usersSheet, earnSheet };
  }

  try {
    if (ss.getSpreadsheetTimeZone() !== TIMEZONE) {
      ss.setSpreadsheetTimeZone(TIMEZONE);
    }
  } catch (e) {}

  if (!usersSheet) {
    usersSheet = ss.insertSheet('Users');
    usersSheet.appendRow(['UserID', 'Password', 'Status', 'Note', 'LastSeen']);
    usersSheet.appendRow(['user1', '123456', 'ON', 'Demo User', '']);
    usersSheet.getRange('1:1').setFontWeight('bold');
  }

  if (!earnSheet) {
    earnSheet = ss.insertSheet('DailyEarnings');
    earnSheet.appendRow(['Date', 'UserID', 'TasksDone', 'TotalEarned', 'LastUpdated']);
    earnSheet.getRange('1:1').setFontWeight('bold');
  }

  cache.put('pr_setup_ok', '1', 600);
  return { usersSheet, earnSheet };
}

function jsonOut(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  ensureSetup(ss);
  return jsonOut({ ok: true, message: 'PR.SOCIAL Controller v3 is Active!' });
}

function scanDailyRows(earnSheet, ssTz, todayStr, userId) {
  const earnValues = earnSheet.getDataRange().getValues();
  const matchingRows = [];
  let todayTasks = 0;
  let todayEarned = 0;

  for (let i = 1; i < earnValues.length; i++) {
    const rawDate = earnValues[i][0];
    let rowDateStr = '';
    if (rawDate instanceof Date) {
      rowDateStr = Utilities.formatDate(rawDate, ssTz, 'yyyy-MM-dd');
    } else {
      rowDateStr = String(rawDate || '').trim().slice(0, 10);
    }

    const rowUser = String(earnValues[i][1] || '').trim();
    if (rowDateStr === todayStr && rowUser === userId) {
      matchingRows.push(i + 1);
      todayTasks += Number(earnValues[i][2] || 0);
      todayEarned += Number(earnValues[i][3] || 0);
    }
  }

  todayEarned = Math.round(todayEarned * 1000000) / 1000000;
  return { matchingRows, todayTasks, todayEarned };
}

function doPost(e) {
  let lock = null;
  let lockAcquired = false;

  try {
    const body = JSON.parse((e && e.postData && e.postData.contents) || '{}');
    const userId = String(body.userId || '').trim();
    const password = String(body.password || '').trim();
    const deltaTasks = Number(body.deltaTasks || 0);
    const deltaEarned = Number(body.deltaEarned || 0);

    if (!userId || !password) {
      return jsonOut({ ok: false, code: 'INVALID_AUTH', message: 'User ID ও Password দিন!' });
    }

    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const { usersSheet, earnSheet } = ensureSetup(ss);

    // 1. Check User ID & Password in "Users" sheet (NO LOCK NEEDED)
    const userRows = usersSheet.getDataRange().getValues();
    let userRowIdx = -1;
    let userStatus = 'OFF';

    for (let i = 1; i < userRows.length; i++) {
      const rowId = String(userRows[i][0] || '').trim();
      const rowPass = String(userRows[i][1] || '').trim();
      if (rowId === userId && rowPass === password) {
        userRowIdx = i + 1;
        userStatus = String(userRows[i][2] || 'OFF').trim().toUpperCase();
        break;
      }
    }

    if (userRowIdx === -1) {
      return jsonOut({ ok: false, code: 'INVALID_AUTH', message: 'User ID বা Password ভুল!' });
    }

    const now = new Date();
    const nowFormatted = Utilities.formatDate(now, TIMEZONE, 'yyyy-MM-dd hh:mm:ss a');
    const todayStr = Utilities.formatDate(now, TIMEZONE, 'yyyy-MM-dd');
    const ssTz = ss.getSpreadsheetTimeZone() || TIMEZONE;
    const cache = CacheService.getScriptCache();

    const needsWrite = (deltaTasks > 0 || deltaEarned > 0);
    let todayTasks = 0;
    let todayEarned = 0;

    if (!needsWrite) {
      // FAST READ-ONLY PATH (NO LOCK): For Login & 25s Heartbeat Checks
      const scan = scanDailyRows(earnSheet, ssTz, todayStr, userId);
      todayTasks = scan.todayTasks;
      todayEarned = scan.todayEarned;

      // Update LastSeen at most once every 60 seconds per user
      const seenKey = 'seen_' + userId;
      if (!cache.get(seenKey)) {
        cache.put(seenKey, '1', 60);
        try {
          usersSheet.getRange(userRowIdx, 5).setNumberFormat('@').setValue(nowFormatted);
        } catch (ignore) {}
      }

      // If duplicate rows exist for today, merge them safely using a quick lock
      if (scan.matchingRows.length > 1) {
        lock = LockService.getScriptLock();
        if (lock.tryLock(6000)) {
          lockAcquired = true;
          const freshScan = scanDailyRows(earnSheet, ssTz, todayStr, userId);
          todayTasks = freshScan.todayTasks;
          todayEarned = freshScan.todayEarned;
          if (freshScan.matchingRows.length > 1) {
            const mainRow = freshScan.matchingRows[0];
            const rowRange = earnSheet.getRange(mainRow, 1, 1, 5);
            rowRange.setNumberFormats([['@', '@', '0', '0.000000', '@']]);
            rowRange.setValues([[todayStr, userId, todayTasks, todayEarned, nowFormatted]]);
            for (let k = freshScan.matchingRows.length - 1; k >= 1; k--) {
              earnSheet.deleteRow(freshScan.matchingRows[k]);
            }
            SpreadsheetApp.flush();
          }
        }
      }
    } else {
      // WRITE PATH: Acquire lock only when actually saving new earnings
      lock = LockService.getScriptLock();
      lockAcquired = lock.tryLock(15000);
      if (!lockAcquired) {
        return jsonOut({
          ok: false,
          code: 'BUSY',
          message: 'Server busy, retrying shortly...'
        });
      }

      // Re-scan inside lock so simultaneous writes never overwrite each other
      const scan = scanDailyRows(earnSheet, ssTz, todayStr, userId);
      todayTasks = scan.todayTasks + deltaTasks;
      todayEarned = Math.round((scan.todayEarned + deltaEarned) * 1000000) / 1000000;

      if (scan.matchingRows.length === 0) {
        const newRowNum = earnSheet.getLastRow() + 1;
        const rowRange = earnSheet.getRange(newRowNum, 1, 1, 5);
        rowRange.setNumberFormats([['@', '@', '0', '0.000000', '@']]);
        rowRange.setValues([[todayStr, userId, todayTasks, todayEarned, nowFormatted]]);
      } else {
        const mainRow = scan.matchingRows[0];
        const rowRange = earnSheet.getRange(mainRow, 1, 1, 5);
        rowRange.setNumberFormats([['@', '@', '0', '0.000000', '@']]);
        rowRange.setValues([[todayStr, userId, todayTasks, todayEarned, nowFormatted]]);

        for (let k = scan.matchingRows.length - 1; k >= 1; k--) {
          earnSheet.deleteRow(scan.matchingRows[k]);
        }
      }

      cache.put('seen_' + userId, '1', 60);
      usersSheet.getRange(userRowIdx, 5).setNumberFormat('@').setValue(nowFormatted);
      SpreadsheetApp.flush();
    }

    // 3. Check if User Status is ON or OFF
    if (userStatus !== 'ON') {
      return jsonOut({
        ok: false,
        code: 'USER_DISABLED',
        message: 'আপনার আইডি OFF করা হয়েছে!',
        todayDate: todayStr,
        todayTasks,
        todayEarned
      });
    }

    return jsonOut({
      ok: true,
      code: 'ACTIVE',
      todayDate: todayStr,
      todayTasks,
      todayEarned
    });
  } catch (err) {
    return jsonOut({ ok: false, code: 'SERVER_ERROR', message: err.message });
  } finally {
    if (lock && lockAcquired) {
      try {
        lock.releaseLock();
      } catch (e) {}
    }
  }
}
