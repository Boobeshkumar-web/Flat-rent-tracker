(function () {
  "use strict";

  var CFG = window.RENT_CONFIG || {};
  var DEMO = !CFG.API_URL;
  var DEMO_KEY = "rent-tracker-demo-v1";
  var DEMO_PIN = "1234";

  var state = {
    data: { roommates: [], months: [], bills: [], payments: [] },
    month: null,
    view: "home",
    pin: sessionStorage.getItem("rent-pin") || "",
    method: "UPI"
  };

  // ---------- helpers ----------
  function $(id) { return document.getElementById(id); }
  function esc(s) {
    return String(s == null ? "" : s).replace(/[&<>"']/g, function (c) {
      return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c];
    });
  }
  function num(v) { var n = parseFloat(String(v == null ? "" : v).replace(/[^0-9.\-]/g, "")); return isNaN(n) ? 0 : n; }
  function inr(n) { return "₹" + Math.round(n).toLocaleString("en-IN"); }
  function ym(d) { return d.getFullYear() + "-" + String(d.getMonth() + 1).padStart(2, "0"); }
  function today() { var d = new Date(); return ym(d) + "-" + String(d.getDate()).padStart(2, "0"); }
  function monthName(m) {
    if (!m) return "";
    var p = m.split("-");
    return new Date(+p[0], +p[1] - 1, 1).toLocaleDateString("en-IN", { month: "long", year: "numeric" });
  }
  function shortDate(s) {
    if (!s) return "";
    var d = new Date(s);
    if (isNaN(d)) return String(s);
    return d.toLocaleDateString("en-IN", { day: "numeric", month: "short" });
  }
  function initials(name) {
    return String(name || "?").trim().split(/\s+/).slice(0, 2).map(function (w) { return w[0]; }).join("").toUpperCase();
  }
  function uid() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 6); }
  function isAdmin() { return !!state.pin; }
  function toast(msg) {
    var t = document.createElement("div");
    t.className = "toast"; t.textContent = msg;
    document.body.appendChild(t);
    setTimeout(function () { t.remove(); }, 2600);
  }

  // ---------- backend ----------
  function demoSeed() {
    var m = ym(new Date());
    var r = [
      { id: "r1", name: "You", phone: "", rent_share: "" },
      { id: "r2", name: "Roommate 1", phone: "", rent_share: "" },
      { id: "r3", name: "Roommate 2", phone: "", rent_share: "" }
    ];
    return {
      roommates: r,
      months: [{ month: m, rent_total: 24000, due_date: m + "-05" }],
      bills: [
        { id: "b1", month: m, name: "Electricity", amount: 1800 },
        { id: "b2", month: m, name: "Wi-Fi", amount: 900 },
        { id: "b3", month: m, name: "Cleaning", amount: 3000 }
      ],
      payments: [
        { id: "p1", month: m, roommate_id: "r1", amount: 9900, date: m + "-01", method: "UPI", note: "", status: "confirmed" },
        { id: "p2", month: m, roommate_id: "r2", amount: 9900, date: m + "-03", method: "UPI", note: "", status: "confirmed" }
      ]
    };
  }
  function demoLoad() {
    try { var s = JSON.parse(localStorage.getItem(DEMO_KEY)); if (s && s.roommates) return s; } catch (e) {}
    var d = demoSeed(); localStorage.setItem(DEMO_KEY, JSON.stringify(d)); return d;
  }
  function demoAction(action, p) {
    var d = demoLoad();
    var adminOnly = action !== "addPayment";
    if (adminOnly && p.pin !== DEMO_PIN) throw new Error("Wrong PIN");
    if (action === "checkPin") return d;
    if (action === "addPayment") {
      d.payments.push({ id: uid(), month: p.month, roommate_id: p.roommate_id, amount: num(p.amount), date: p.date, method: p.method, note: p.note || "", status: p.pin === DEMO_PIN ? "confirmed" : "pending" });
    } else if (action === "confirmPayment") {
      d.payments.forEach(function (x) { if (x.id === p.id) x.status = "confirmed"; });
    } else if (action === "deletePayment") {
      d.payments = d.payments.filter(function (x) { return x.id !== p.id; });
    } else if (action === "saveMonth") {
      d.months = d.months.filter(function (x) { return x.month !== p.month; });
      d.months.push({ month: p.month, rent_total: num(p.rent_total), due_date: p.due_date });
    } else if (action === "addBill") {
      d.bills.push({ id: uid(), month: p.month, name: p.name, amount: num(p.amount) });
    } else if (action === "deleteBill") {
      d.bills = d.bills.filter(function (x) { return x.id !== p.id; });
    } else if (action === "saveRoommate") {
      var ex = d.roommates.filter(function (x) { return x.id === p.id; })[0];
      if (ex) { ex.name = p.name; ex.phone = p.phone; ex.rent_share = p.rent_share; }
      else d.roommates.push({ id: uid(), name: p.name, phone: p.phone, rent_share: p.rent_share });
    } else if (action === "deleteRoommate") {
      d.roommates = d.roommates.filter(function (x) { return x.id !== p.id; });
    }
    localStorage.setItem(DEMO_KEY, JSON.stringify(d));
    return d;
  }

  function load() {
    if (DEMO) return Promise.resolve(demoLoad());
    return fetch(CFG.API_URL).then(function (r) { return r.json(); }).then(function (res) {
      if (!res.ok) throw new Error(res.error || "Couldn't load");
      return res.data;
    });
  }
  function call(action, payload) {
    payload = Object.assign({}, payload, { action: action, pin: state.pin });
    if (DEMO) {
      try { return Promise.resolve(demoAction(action, payload)); } catch (e) { return Promise.reject(e); }
    }
    // text/plain avoids a CORS preflight, which Apps Script can't answer.
    return fetch(CFG.API_URL, { method: "POST", headers: { "Content-Type": "text/plain;charset=utf-8" }, body: JSON.stringify(payload) })
      .then(function (r) { return r.json(); })
      .then(function (res) { if (!res.ok) throw new Error(res.error || "Couldn't save"); return res.data; });
  }
  function run(action, payload, okMsg) {
    return call(action, payload).then(function (d) {
      state.data = normalize(d); render(); if (okMsg) toast(okMsg);
    }).catch(function (e) { toast(e.message || "Something went wrong"); throw e; });
  }

  function normalize(d) {
    d = d || {};
    ["roommates", "months", "bills", "payments"].forEach(function (k) { if (!Array.isArray(d[k])) d[k] = []; });
    d.months.forEach(function (m) { m.month = String(m.month).slice(0, 7); });
    d.months.sort(function (a, b) { return a.month < b.month ? -1 : 1; });
    return d;
  }

  // ---------- money maths ----------
  function monthInfo(m) {
    var d = state.data;
    var mo = d.months.filter(function (x) { return x.month === m; })[0] || { month: m, rent_total: 0, due_date: "" };
    var bills = d.bills.filter(function (b) { return String(b.month).slice(0, 7) === m; });
    var billsTotal = bills.reduce(function (s, b) { return s + num(b.amount); }, 0);
    var rent = num(mo.rent_total);
    var people = d.roommates;
    var n = people.length || 1;
    var people2 = people.map(function (r) {
      var share = String(r.rent_share).trim() !== "" ? num(r.rent_share) : rent / n;
      var due = share + billsTotal / n;
      var pays = d.payments.filter(function (p) { return String(p.month).slice(0, 7) === m && p.roommate_id === r.id; });
      var paid = pays.filter(function (p) { return p.status === "confirmed"; }).reduce(function (s, p) { return s + num(p.amount); }, 0);
      var pending = pays.filter(function (p) { return p.status !== "confirmed"; }).reduce(function (s, p) { return s + num(p.amount); }, 0);
      var status = paid >= due - 0.5 ? "paid" : pending > 0 ? "pending" : "owes";
      var last = pays.slice().sort(function (a, b) { return a.date < b.date ? 1 : -1; })[0];
      return { r: r, due: due, paid: paid, pending: pending, status: status, last: last };
    });
    var total = rent + billsTotal;
    var collected = people2.reduce(function (s, x) { return s + Math.min(x.paid, x.due); }, 0);
    return { mo: mo, bills: bills, billsTotal: billsTotal, rent: rent, people: people2, total: total, collected: collected, each: total / n };
  }

  // ---------- views ----------
  function viewHome() {
    var i = monthInfo(state.month);
    if (!state.data.months.length) {
      return '<div class="card empty">No months yet. ' + (isAdmin() ? 'Add one on the Bills tab.' : 'Ask the admin to add this month.') + '</div>';
    }
    var pct = i.total ? Math.min(100, Math.round(i.collected / i.total * 100)) : 0;
    var paidCount = i.people.filter(function (x) { return x.status === "paid"; }).length;
    var rows = i.people.map(function (x) {
      var sub, right;
      if (x.status === "paid") {
        sub = "Paid " + shortDate(x.last && x.last.date) + (x.last ? " · " + esc(x.last.method) : "");
        right = '<span class="badge paid">Paid</span>';
      } else if (x.status === "pending") {
        sub = inr(x.pending) + " waiting for confirmation";
        right = '<span class="badge pending">Pending</span>';
      } else {
        sub = '<span class="owe-text">Owes ' + inr(x.due - x.paid) + '</span>';
        right = remindLink(x, i);
      }
      return '<div class="item"><div class="avatar">' + esc(initials(x.r.name)) + '</div><div class="grow"><span class="name">' + esc(x.r.name) + '</span><span class="small muted">' + sub + '</span></div>' + right + '</div>';
    }).join("");
    var bills = i.bills.length ? i.bills.map(function (b) {
      return '<div class="card bill"><span class="small muted">' + esc(b.name) + '</span><b>' + inr(num(b.amount)) + '</b></div>';
    }).join("") : '<div class="card empty" style="grid-column: 1 / -1">No shared bills this month.</div>';

    return '' +
      '<section class="summary" aria-label="This month">' +
        '<div class="between"><span class="soft">Collected this month</span><span class="soft">' + (i.mo.due_date ? "Due " + esc(shortDate(i.mo.due_date)) : "") + '</span></div>' +
        '<div class="row" style="align-items: baseline"><span class="big">' + inr(i.collected) + '</span><span class="soft" style="font-size: 15px">of ' + inr(i.total) + '</span></div>' +
        '<div class="bar" role="progressbar" aria-valuenow="' + pct + '" aria-valuemin="0" aria-valuemax="100"><div style="width:' + pct + '%"></div></div>' +
        '<div class="row soft" style="gap: 16px; flex-wrap: wrap; color: #DDEBE9">' +
          '<span>Rent ' + inr(i.rent) + '</span><span>Bills ' + inr(i.billsTotal) + '</span><span>Each ' + inr(i.each) + '</span>' +
        '</div>' +
      '</section>' +
      '<div class="between"><h2>Roommates</h2><span class="small muted">' + paidCount + ' of ' + i.people.length + ' paid</span></div>' +
      '<div class="card list">' + (rows || '<div class="empty">No roommates yet.</div>') + '</div>' +
      '<div class="between"><h2>Shared bills</h2><a href="#bills" class="small" style="font-weight:600; text-decoration:none">' + (isAdmin() ? "Add bill" : "See bills") + '</a></div>' +
      '<div class="bills-grid">' + bills + '</div>';
  }

  function remindLink(x, i) {
    var digits = String(x.r.phone || "").replace(/\D/g, "");
    if (digits.length === 10) digits = (CFG.COUNTRY_CODE || "") + digits;
    var msg = "Hi " + x.r.name + ", a quick reminder that your share for " + monthName(state.month) +
      " is " + inr(x.due - x.paid) + (i.mo.due_date ? ", due " + shortDate(i.mo.due_date) : "") +
      ". Please log it on the rent site once you've paid. Thanks!";
    var href = "https://wa.me/" + digits + "?text=" + encodeURIComponent(msg);
    return '<a class="btn warn small" target="_blank" rel="noopener" href="' + esc(href) + '">Remind</a>';
  }

  function viewPayments() {
    var d = state.data, m = state.month;
    var opts = d.roommates.map(function (r) { return '<option value="' + esc(r.id) + '">' + esc(r.name) + '</option>'; }).join("");
    var pays = d.payments.filter(function (p) { return String(p.month).slice(0, 7) === m; })
      .sort(function (a, b) { return a.date < b.date ? -1 : 1; });
    var byId = {}; d.roommates.forEach(function (r) { byId[r.id] = r.name; });
    var rows = pays.map(function (p) {
      var actions = "";
      if (isAdmin()) {
        actions = (p.status !== "confirmed" ? '<button class="btn small" data-confirm="' + esc(p.id) + '">Confirm</button> ' : "") +
          '<button class="btn ghost small" data-delpay="' + esc(p.id) + '" aria-label="Delete payment">Delete</button>';
      }
      return '<tr><th scope="row">' + esc(byId[p.roommate_id] || "Former roommate") +
        (p.status !== "confirmed" ? ' <span class="badge pending">Pending</span>' : "") +
        (p.note ? '<div class="small muted">' + esc(p.note) + '</div>' : "") +
        '</th><td class="muted">' + esc(shortDate(p.date)) + '<div class="small">' + esc(p.method) + '</div></td><td class="num">' + inr(num(p.amount)) +
        (actions ? '<div class="row" style="justify-content:flex-end; margin-top:6px">' + actions + '</div>' : "") + '</td></tr>';
    }).join("");
    var each = monthInfo(m);
    var firstDue = each.people[0] ? Math.max(0, Math.round(each.people[0].due - each.people[0].paid)) : "";

    return '' +
      '<form id="payForm" class="card pad stack">' +
        '<h2>Record a payment for ' + esc(monthName(m)) + '</h2>' +
        '<div class="field"><label for="payWho">Who paid</label><select id="payWho" required>' + opts + '</select></div>' +
        '<div class="grid2">' +
          '<div class="field"><label for="payAmt">Amount (₹)</label><input id="payAmt" inputmode="decimal" required value="' + esc(firstDue) + '"></div>' +
          '<div class="field"><label for="payDate">Date</label><input id="payDate" type="date" required value="' + today() + '"></div>' +
        '</div>' +
        '<div class="field"><span class="label" id="methodLabel">Paid by</span><div class="seg" role="group" aria-labelledby="methodLabel">' +
          ["UPI", "Cash", "Bank"].map(function (x) { return '<button type="button" data-method="' + x + '" aria-pressed="' + (state.method === x) + '">' + x + '</button>'; }).join("") +
        '</div></div>' +
        '<div class="field"><label for="payNote">Note (optional)</label><input id="payNote" placeholder="UPI ref or anything to remember"></div>' +
        '<button class="btn block" type="submit">Save payment</button>' +
        (isAdmin() ? "" : '<p class="small muted" style="margin:0">The admin confirms each payment before it counts as paid.</p>') +
      '</form>' +
      '<div class="between"><h2>' + esc(monthName(m)) + ' so far</h2><span class="small muted">Rent + bills</span></div>' +
      (rows ? '<table class="t"><thead><tr><th scope="col" style="width:42%">Who</th><th scope="col" style="width:26%">Date</th><th scope="col" style="width:32%; text-align:right">Amount</th></tr></thead><tbody>' + rows + '</tbody></table>'
            : '<div class="card empty">No payments logged yet.</div>');
  }

  function viewBills() {
    var i = monthInfo(state.month);
    var rows = i.bills.map(function (b) {
      return '<div class="item"><div class="grow"><span class="name">' + esc(b.name) + '</span><span class="small muted">' + inr(num(b.amount) / (state.data.roommates.length || 1)) + ' each</span></div><b>' + inr(num(b.amount)) + '</b>' +
        (isAdmin() ? '<button class="btn ghost small" data-delbill="' + esc(b.id) + '">Delete</button>' : "") + '</div>';
    }).join("");
    var admin = isAdmin() ? '' +
      '<form id="billForm" class="card pad stack"><h2>Add a bill</h2>' +
        '<div class="grid2"><div class="field"><label for="billName">Bill</label><input id="billName" required placeholder="Electricity"></div>' +
        '<div class="field"><label for="billAmt">Amount (₹)</label><input id="billAmt" inputmode="decimal" required></div></div>' +
        '<button class="btn" type="submit">Add bill</button></form>' +
      '<form id="monthForm" class="card pad stack"><h2>Set up a month</h2>' +
        '<div class="grid2"><div class="field"><label for="mMonth">Month</label><input id="mMonth" type="month" required value="' + esc(state.month || ym(new Date())) + '"></div>' +
        '<div class="field"><label for="mRent">Total rent (₹)</label><input id="mRent" inputmode="decimal" required value="' + esc(i.rent || "") + '"></div></div>' +
        '<div class="field"><label for="mDue">Due date</label><input id="mDue" type="date" value="' + esc(i.mo.due_date ? String(i.mo.due_date).slice(0, 10) : "") + '"></div>' +
        '<button class="btn" type="submit">Save month</button></form>' : "";
    return '<div class="between"><h2>Bills for ' + esc(monthName(state.month)) + '</h2><span class="small muted">Total ' + inr(i.billsTotal) + '</span></div>' +
      '<div class="card list">' + (rows || '<div class="empty">No bills this month.</div>') + '</div>' + admin;
  }

  function viewPeople() {
    var i = monthInfo(state.month);
    var rows = i.people.map(function (x) {
      var r = x.r;
      return '<div class="item"><div class="avatar">' + esc(initials(r.name)) + '</div><div class="grow"><span class="name">' + esc(r.name) + '</span><span class="small muted">' +
        (String(r.rent_share).trim() !== "" ? "Fixed rent share " + inr(num(r.rent_share)) : "Equal rent share") + ' · this month ' + inr(x.due) + '</span></div>' +
        (isAdmin() ? '<button class="btn ghost small" data-edit="' + esc(r.id) + '">Edit</button>' : "") + '</div>';
    }).join("");
    var admin = isAdmin() ? '' +
      '<form id="personForm" class="card pad stack"><h2 id="personTitle">Add a roommate</h2><input type="hidden" id="pId">' +
        '<div class="field"><label for="pName">Name</label><input id="pName" required></div>' +
        '<div class="grid2"><div class="field"><label for="pPhone">WhatsApp number</label><input id="pPhone" inputmode="tel" placeholder="10-digit mobile"></div>' +
        '<div class="field"><label for="pShare">Fixed rent share (₹)</label><input id="pShare" inputmode="decimal" placeholder="Blank = equal split"></div></div>' +
        '<div class="row"><button class="btn" type="submit">Save</button><button class="btn ghost" type="button" id="pDelete" hidden>Remove roommate</button></div></form>' : "";
    return '<h2>People</h2><div class="card list">' + (rows || '<div class="empty">No roommates yet.</div>') + '</div>' + admin;
  }

  // ---------- render + events ----------
  function pickMonth() {
    var ms = state.data.months.map(function (x) { return x.month; });
    if (state.month && ms.indexOf(state.month) !== -1) return;
    var now = ym(new Date());
    state.month = ms.indexOf(now) !== -1 ? now : (ms[ms.length - 1] || now);
  }

  function render() {
    pickMonth();
    var sel = $("monthSelect");
    var ms = state.data.months.map(function (x) { return x.month; });
    if (ms.indexOf(state.month) === -1) ms.push(state.month);
    sel.innerHTML = ms.map(function (m) { return '<option value="' + esc(m) + '"' + (m === state.month ? " selected" : "") + '>' + esc(monthName(m)) + '</option>'; }).join("");
    $("monthLabel").textContent = monthName(state.month);
    $("adminBtn").classList.toggle("on", isAdmin());
    $("adminBtn").setAttribute("aria-label", isAdmin() ? "Leave admin mode" : "Admin mode");
    var banner = $("banner");
    var notes = [];
    if (DEMO) notes.push("Demo mode: sample data saved only in this browser. Admin PIN is 1234.");
    if (isAdmin()) notes.push("Admin mode is on.");
    banner.hidden = !notes.length; banner.textContent = notes.join(" ");
    var views = { home: viewHome, payments: viewPayments, bills: viewBills, people: viewPeople };
    $("view").innerHTML = (views[state.view] || viewHome)();
    document.querySelectorAll(".nav a").forEach(function (a) { a.classList.toggle("active", a.dataset.view === state.view); });
    $("pageTitle").textContent = { home: "Flat rent", payments: "Payments", bills: "Bills", people: "People" }[state.view] || "Flat rent";
  }

  function busy(form, on) { var b = form.querySelector('button[type="submit"]'); if (b) b.disabled = on; }

  document.addEventListener("submit", function (e) {
    var f = e.target, id = f.id;
    if (id === "pinForm") return;
    e.preventDefault();
    busy(f, true);
    var done = function () { busy(f, false); };
    if (id === "payForm") {
      run("addPayment", { month: state.month, roommate_id: $("payWho").value, amount: num($("payAmt").value), date: $("payDate").value, method: state.method, note: $("payNote").value.trim() },
        isAdmin() ? "Payment saved" : "Saved. The admin will confirm it.").then(done, done);
    } else if (id === "billForm") {
      run("addBill", { month: state.month, name: $("billName").value.trim(), amount: num($("billAmt").value) }, "Bill added").then(done, done);
    } else if (id === "monthForm") {
      var m = $("mMonth").value;
      run("saveMonth", { month: m, rent_total: num($("mRent").value), due_date: $("mDue").value }, "Month saved").then(function () { state.month = m; render(); done(); }, done);
    } else if (id === "personForm") {
      run("saveRoommate", { id: $("pId").value, name: $("pName").value.trim(), phone: $("pPhone").value.trim(), rent_share: $("pShare").value.trim() }, "Roommate saved").then(done, done);
    }
  });

  document.addEventListener("click", function (e) {
    var t = e.target.closest("button, a");
    if (!t) return;
    if (t.dataset.method) { state.method = t.dataset.method; document.querySelectorAll("[data-method]").forEach(function (b) { b.setAttribute("aria-pressed", b.dataset.method === state.method); }); }
    else if (t.dataset.confirm) run("confirmPayment", { id: t.dataset.confirm }, "Payment confirmed").catch(function () {});
    else if (t.dataset.delpay) { if (confirm("Delete this payment?")) run("deletePayment", { id: t.dataset.delpay }, "Payment deleted").catch(function () {}); }
    else if (t.dataset.delbill) { if (confirm("Delete this bill?")) run("deleteBill", { id: t.dataset.delbill }, "Bill deleted").catch(function () {}); }
    else if (t.dataset.edit) {
      var r = state.data.roommates.filter(function (x) { return x.id === t.dataset.edit; })[0];
      if (r) { $("pId").value = r.id; $("pName").value = r.name; $("pPhone").value = r.phone || ""; $("pShare").value = r.rent_share || ""; $("personTitle").textContent = "Edit " + r.name; $("pDelete").hidden = false; $("pName").focus(); }
    } else if (t.id === "pDelete") {
      if (confirm("Remove this roommate? Their past payments stay in the Sheet.")) run("deleteRoommate", { id: $("pId").value }, "Roommate removed").catch(function () {});
    }
  });

  $("monthSelect").addEventListener("change", function () { state.month = this.value; render(); });

  $("adminBtn").addEventListener("click", function () {
    if (isAdmin()) { state.pin = ""; sessionStorage.removeItem("rent-pin"); render(); toast("Admin mode off"); return; }
    $("pinError").hidden = true; $("pinInput").value = "";
    $("pinDialog").showModal();
  });
  $("pinCancel").addEventListener("click", function () { $("pinDialog").close(); });
  $("pinForm").addEventListener("submit", function (e) {
    e.preventDefault();
    var pin = $("pinInput").value;
    var prev = state.pin; state.pin = pin;
    call("checkPin", {}).then(function (d) {
      sessionStorage.setItem("rent-pin", pin); state.data = normalize(d);
      $("pinDialog").close(); render(); toast("Admin mode on");
    }).catch(function () { state.pin = prev; $("pinError").hidden = false; });
  });

  function route() { state.view = (location.hash || "#home").slice(1); render(); }
  window.addEventListener("hashchange", route);

  load().then(function (d) { state.data = normalize(d); route(); })
    .catch(function (e) { $("view").innerHTML = '<div class="card empty">Couldn\'t load the data. Check the API_URL in config.js.<br><span class="small">' + esc(e.message) + '</span></div>'; });
})();
