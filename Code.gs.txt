/**
 * Rent tracker backend: Google Apps Script bound to your Google Sheet.
 * 1. Run setup() once from the editor (it creates the tabs).
 * 2. Project Settings > Script properties: add ADMIN_PIN with your own PIN.
 * 3. Deploy > New deployment > Web app: Execute as "Me", Who has access "Anyone".
 */

var TABS = {
  Roommates: ["id", "name", "phone", "rent_share"],
  Months: ["month", "rent_total", "due_date"],
  Bills: ["id", "month", "name", "amount"],
  Payments: ["id", "month", "roommate_id", "amount", "date", "method", "note", "status"]
};
var KEYS = { Roommates: "roommates", Months: "months", Bills: "bills", Payments: "payments" };

function setup() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  Object.keys(TABS).forEach(function (name) {
    var sh = ss.getSheetByName(name) || ss.insertSheet(name);
    sh.getRange(1, 1, 1, TABS[name].length).setValues([TABS[name]]).setFontWeight("bold");
    sh.getRange("A:Z").setNumberFormat("@"); // keep everything as plain text so months like 2026-12 stay as typed
    sh.setFrozenRows(1);
  });
}

function doGet() {
  return json({ ok: true, data: readAll() });
}

function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.waitLock(10000);
  try {
    var p = JSON.parse(e.postData.contents || "{}");
    var admin = isAdmin(p.pin);
    var a = p.action;
    if (a !== "addPayment" && !admin) return json({ ok: false, error: "Wrong PIN" });

    if (a === "checkPin") {
      // nothing to change
    } else if (a === "addPayment") {
      var amount = Number(p.amount);
      if (!p.roommate_id || !p.month || !(amount > 0)) return json({ ok: false, error: "Fill in who, month and amount" });
      append("Payments", { id: uid(), month: clean(p.month, 7), roommate_id: clean(p.roommate_id, 40), amount: amount,
        date: clean(p.date, 10), method: clean(p.method, 10), note: clean(p.note, 200), status: admin ? "confirmed" : "pending" });
    } else if (a === "confirmPayment") {
      update("Payments", "id", p.id, { status: "confirmed" });
    } else if (a === "deletePayment") {
      remove("Payments", "id", p.id);
    } else if (a === "saveMonth") {
      var m = clean(p.month, 7);
      if (!update("Months", "month", m, { rent_total: Number(p.rent_total) || 0, due_date: clean(p.due_date, 10) })) {
        append("Months", { month: m, rent_total: Number(p.rent_total) || 0, due_date: clean(p.due_date, 10) });
      }
    } else if (a === "addBill") {
      append("Bills", { id: uid(), month: clean(p.month, 7), name: clean(p.name, 60), amount: Number(p.amount) || 0 });
    } else if (a === "deleteBill") {
      remove("Bills", "id", p.id);
    } else if (a === "saveRoommate") {
      var row = { name: clean(p.name, 60), phone: clean(p.phone, 20), rent_share: clean(p.rent_share, 12) };
      if (!p.id || !update("Roommates", "id", p.id, row)) { row.id = uid(); append("Roommates", row); }
    } else if (a === "deleteRoommate") {
      remove("Roommates", "id", p.id);
    } else {
      return json({ ok: false, error: "Unknown action" });
    }
    return json({ ok: true, data: readAll() });
  } catch (err) {
    return json({ ok: false, error: String(err && err.message || err) });
  } finally {
    lock.releaseLock();
  }
}

// ---------- helpers ----------
function isAdmin(pin) {
  var real = PropertiesService.getScriptProperties().getProperty("ADMIN_PIN");
  return !!real && String(pin || "") === real;
}
function sheet(name) { return SpreadsheetApp.getActiveSpreadsheet().getSheetByName(name); }
function uid() { return Utilities.getUuid().slice(0, 8); }
function clean(v, max) {
  var s = String(v == null ? "" : v).trim().slice(0, max);
  return /^[=+\-@]/.test(s) ? "'" + s : s; // stop text being read as a formula
}
function cellText(v) {
  if (v instanceof Date) return Utilities.formatDate(v, Session.getScriptTimeZone(), "yyyy-MM-dd");
  return v;
}
function readTab(name) {
  var values = sheet(name).getDataRange().getValues();
  var head = values.shift();
  return values.filter(function (r) { return r.join("") !== ""; }).map(function (r) {
    var o = {};
    head.forEach(function (h, i) { o[h] = cellText(r[i]); });
    return o;
  });
}
function readAll() {
  var out = {};
  Object.keys(TABS).forEach(function (name) { out[KEYS[name]] = readTab(name); });
  return out;
}
function append(name, obj) {
  sheet(name).appendRow(TABS[name].map(function (h) { return obj[h] == null ? "" : obj[h]; }));
}
function findRow(name, key, val) {
  var sh = sheet(name);
  var col = TABS[name].indexOf(key) + 1;
  var last = sh.getLastRow();
  if (last < 2) return -1;
  var vals = sh.getRange(2, col, last - 1, 1).getValues();
  for (var i = 0; i < vals.length; i++) if (String(cellText(vals[i][0])) === String(val)) return i + 2;
  return -1;
}
function update(name, key, val, obj) {
  var r = findRow(name, key, val);
  if (r < 0) return false;
  var sh = sheet(name);
  Object.keys(obj).forEach(function (k) {
    var c = TABS[name].indexOf(k) + 1;
    if (c > 0) sh.getRange(r, c).setValue(obj[k]);
  });
  return true;
}
function remove(name, key, val) {
  var r = findRow(name, key, val);
  if (r > 0) sheet(name).deleteRow(r);
}
function json(o) {
  return ContentService.createTextOutput(JSON.stringify(o)).setMimeType(ContentService.MimeType.JSON);
}
