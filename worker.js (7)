// Nexus Anonymous Chat Bot - Cloudflare Workers + D1
//
// Required:  D1 binding named DB, secret BOT_TOKEN
// Optional:  ADMIN_IDS (comma separated Telegram ids), BROADCAST_CHUNK, GAP_MIN_SECONDS,
//            GAP_MAX_SECONDS, AUTO_BAN_REPORTS
// After deploy open  https://<your-worker>.workers.dev/setup  once.

// ---------------------------------------------------------------- Config

const DEFAULTS = {
  GAP_MIN_SECONDS: 10, // do log ke beech kam se kam itna gap, phir wahi dobara match ho sakte hain
  GAP_MAX_SECONDS: 15, // aur zyada se zyada itna (random)
  BROADCAST_CHUNK: 30, // ek baar mein itne users ko broadcast (free plan ki limit ke andar)
  AUTO_BAN_REPORTS: 5, // itne alag alag users report karein to auto ban
  MAX_PENDING_MEDIA: 10, // request ke intezaar mein ek category ke max items
  WARN_AFTER_REPORTS: 3, // itne alag users ki report ke baad har nayi report par warning
  MIN_REPORT_TEXT: 25, // underage report / appeal mein kam se kam itne characters
};
const MAX_SAVED = 10; // ek user ke max saved partners
const CODE_VERSION = "v33-stuck-12h"; // worker URL kholne par dikhta hai, isse pata chalta hai nayi file live hui ya nahi
const cfg = (env, key) => {
  const v = Number(env[key]);
  return Number.isFinite(v) && v > 0 ? v : DEFAULTS[key];
};

const IST_OFFSET = 330 * 60; // admin ko time IST mein dikhta hai

const CAT_OF = {
  photo: "photo",
  sticker: "sticker",
  video: "video",
  video_note: "video",
  animation: "video",
  document: "file",
  audio: "file",
  voice: "file",
};
const CAT_NAME = { photo: "photo", sticker: "sticker", video: "video", file: "file or voice message" };
const CAT_PLURAL = { photo: "photos", sticker: "stickers", video: "videos", file: "files and voice messages" };

// Typed hone ki sambhavna kam rakhne ke liye lambe labels
const BTN_NEXT = "⏭ Next Partner";
const BTN_STOP = "⛔ Stop Chat";
const BTN_SAVE = "💾 Save Partner";
const BTN_SAVED = "📂 Saved Partners";
const BTN_PLAY = "🎮 Play Game";
const BTN_HIDE = "🔽 Hide Menu";
const BTN_SEARCH = "🔍 Find Partner";
const BTN_PROFILE = "👤 My Profile";
const BTN_FEEDBACK = "💬 Feedback";
const BTN_ID = "🆔 My ID";
const BTN_INVITE = "🤝 Invite Friends";
const BUTTONS = [BTN_NEXT, BTN_STOP, BTN_SAVE, BTN_SAVED, BTN_PLAY, BTN_HIDE, BTN_SEARCH, BTN_PROFILE, BTN_FEEDBACK, BTN_ID, BTN_INVITE];
// purane keyboard wale users abhi purane labels bhejenge, unhe naye button maano
const LEGACY_BTN = { "Next Partner": BTN_NEXT, "Stop Chat": BTN_STOP, "Save Partner": BTN_SAVE, "Saved Partners": BTN_SAVED };

// Teen keyboard: chat ke andar sirf kaam ke buttons, search me sirf Stop, chat ke bahar poora menu
const CHAT_KEYBOARD = { keyboard: [[{ text: BTN_NEXT }, { text: BTN_STOP }], [{ text: BTN_SAVE }, { text: BTN_PLAY }]], resize_keyboard: true };
const SEARCH_KEYBOARD = { keyboard: [[{ text: BTN_STOP }]], resize_keyboard: true };
const IDLE_KEYBOARD = { keyboard: [[{ text: BTN_SEARCH }, { text: BTN_SAVED }], [{ text: BTN_PROFILE }, { text: BTN_INVITE }], [{ text: BTN_FEEDBACK }]], resize_keyboard: true };
// Code me jahan MAIN_KEYBOARD likha hai, send() user ki halat dekhkar sahi keyboard khud chun leta hai
const MAIN_KEYBOARD = { keyboard: IDLE_KEYBOARD.keyboard, resize_keyboard: true };

const MATCH_MSG = "**Connected with a stranger.** Say hello!\nUse the buttons below to control the chat.";
const FEEDBACK_TEXT = "If you wish, report your partner. It helps us keep the community safe.";
const REASONS = { sp: "Spam / Advertising", vg: "Vulgar partner", ua: "Underage user", rp: "Other report" };
const BAN_LADDER_DAYS = [30, 365]; // 1st ban 30 din, 2nd 1 saal, 3rd se permanent
const APPEAL_KB = { inline_keyboard: [[{ text: "Appeal", callback_data: "appeal_start" }]] };

// ---------------------------------------------------------------- Schema

const SCHEMA = [
  `CREATE TABLE IF NOT EXISTS users (
    user_id INTEGER PRIMARY KEY,
    username TEXT,
    gender TEXT,
    age TEXT,
    language TEXT,
    waiting_nick INTEGER,
    created_at INTEGER,
    last_seen INTEGER,
    banned INTEGER DEFAULT 0,
    ban_reason TEXT
  )`,
  `CREATE TABLE IF NOT EXISTS saved_partners (
    user_id INTEGER, partner_id INTEGER, nickname TEXT,
    PRIMARY KEY (user_id, partner_id)
  )`,
  `CREATE TABLE IF NOT EXISTS chats (user_id INTEGER PRIMARY KEY, partner_id INTEGER NOT NULL)`,
  `CREATE TABLE IF NOT EXISTS msg_map (chat_id INTEGER NOT NULL, mid INTEGER NOT NULL, other_mid INTEGER NOT NULL, PRIMARY KEY (chat_id, mid))`,
  `CREATE TABLE IF NOT EXISTS queue (user_id INTEGER PRIMARY KEY, ts INTEGER NOT NULL)`,
  `CREATE TABLE IF NOT EXISTS recent (
    user_id INTEGER PRIMARY KEY, partner_id INTEGER NOT NULL, ts INTEGER NOT NULL, gap INTEGER DEFAULT 15
  )`,
  `CREATE TABLE IF NOT EXISTS media_consent (
    sender_id INTEGER, receiver_id INTEGER, cat TEXT, state TEXT NOT NULL,
    PRIMARY KEY (sender_id, receiver_id, cat)
  )`,
  `CREATE TABLE IF NOT EXISTS media_pending (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sender_id INTEGER, receiver_id INTEGER, cat TEXT, kind TEXT, file_id TEXT
  )`,
  `CREATE TABLE IF NOT EXISTS reports (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    reporter_id INTEGER, reported_id INTEGER, reason TEXT, ts INTEGER
  )`,
  `CREATE INDEX IF NOT EXISTS idx_reports_reported ON reports (reported_id, ts)`,
  `CREATE TABLE IF NOT EXISTS daily_stats (day TEXT PRIMARY KEY, chats INTEGER DEFAULT 0)`,
  `CREATE TABLE IF NOT EXISTS settings (key TEXT PRIMARY KEY, value TEXT)`,
  `CREATE TABLE IF NOT EXISTS broadcasts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    admin_id INTEGER, mode TEXT, text TEXT, from_chat_id INTEGER, from_message_id INTEGER,
    status TEXT, total INTEGER DEFAULT 0, sent INTEGER DEFAULT 0, failed INTEGER DEFAULT 0,
    cursor INTEGER DEFAULT 0, lock_until INTEGER, created_at INTEGER, finished_at INTEGER
  )`,
  `CREATE TABLE IF NOT EXISTS user_state (user_id INTEGER PRIMARY KEY, kind TEXT, data TEXT, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS ratings (rater_id INTEGER, rated_id INTEGER, v INTEGER, day TEXT, PRIMARY KEY (rater_id, rated_id, day))`,
  `CREATE TABLE IF NOT EXISTS blocks (user_id INTEGER, blocked_id INTEGER, PRIMARY KEY (user_id, blocked_id))`,
  `CREATE TABLE IF NOT EXISTS saved_requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT, from_id INTEGER, to_id INTEGER, kind TEXT, ts INTEGER, status TEXT
  )`,
  `CREATE INDEX IF NOT EXISTS idx_sr_to ON saved_requests (to_id, status)`,
  `CREATE TABLE IF NOT EXISTS notices (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, text TEXT, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS warnings (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, admin_id INTEGER, text TEXT, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS referrals (invitee_id INTEGER PRIMARY KEY, inviter_id INTEGER, ts INTEGER, status TEXT)`,
  `CREATE INDEX IF NOT EXISTS idx_ref_inviter ON referrals (inviter_id, status)`,
  `CREATE TABLE IF NOT EXISTS user_sources (user_id INTEGER PRIMARY KEY, source TEXT, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS feedback (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, kind TEXT, text TEXT, ts INTEGER, status TEXT DEFAULT 'new')`,
  `CREATE TABLE IF NOT EXISTS games (
    id INTEGER PRIMARY KEY AUTOINCREMENT, p1 INTEGER, p2 INTEGER, board TEXT, xid INTEGER, turn INTEGER, status TEXT,
    m1 INTEGER, m2 INTEGER, last_act INTEGER, turn_ts INTEGER, miss1 INTEGER DEFAULT 0, miss2 INTEGER DEFAULT 0
  )`,
  `CREATE TABLE IF NOT EXISTS link_state (
    user_id INTEGER PRIMARY KEY, verified INTEGER DEFAULT 0, links_left INTEGER DEFAULT 0, tries INTEGER DEFAULT 0,
    sent INTEGER DEFAULT 0, flagged INTEGER DEFAULT 0, pending TEXT, target TEXT
  )`,
  `CREATE TABLE IF NOT EXISTS community_ok (user_id INTEGER PRIMARY KEY, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS community_left (user_id INTEGER PRIMARY KEY, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS admins (user_id INTEGER PRIMARY KEY, perms TEXT NOT NULL DEFAULT '', added_by INTEGER, ts INTEGER)`,
  `CREATE TABLE IF NOT EXISTS admin_log (id INTEGER PRIMARY KEY AUTOINCREMENT, ts INTEGER NOT NULL, admin_id INTEGER, action TEXT, target INTEGER, detail TEXT)`,
  `CREATE TABLE IF NOT EXISTS posts (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER NOT NULL, text TEXT NOT NULL, ts INTEGER NOT NULL, status TEXT DEFAULT 'pending', decided_by INTEGER)`,
  `CREATE TABLE IF NOT EXISTS post_msgs (post_id INTEGER NOT NULL, admin_id INTEGER NOT NULL, message_id INTEGER NOT NULL)`,
  `CREATE TABLE IF NOT EXISTS appeals (
    id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, text TEXT, ts INTEGER, status TEXT
  )`,
];

let schemaReady = false;
async function ensureSchema(env) {
  if (schemaReady) return;
  // Is version ka schema pehle ban chuka hai to dobara kuch mat chalao (cold start tez rahe)
  try {
    const sv = await env.DB.prepare("SELECT value FROM settings WHERE key = 'schema_version'").first();
    if (sv && sv.value === CODE_VERSION) {
      schemaReady = true;
      return;
    }
  } catch (e) {} // table pehli baar nahi hoti
  await env.DB.batch(SCHEMA.map((s) => env.DB.prepare(s)));
  // purane version ke database ko naye columns de do
  const addMissing = async (table, defs) => {
    const have = (await env.DB.prepare(`PRAGMA table_info(${table})`).all()).results.map((r) => r.name);
    for (const [name, def] of Object.entries(defs)) {
      if (!have.includes(name)) await env.DB.prepare(`ALTER TABLE ${table} ADD COLUMN ${name} ${def}`).run();
    }
  };
  await addMissing("users", {
    created_at: "INTEGER", last_seen: "INTEGER", banned: "INTEGER DEFAULT 0", ban_reason: "TEXT",
    ban_until: "INTEGER", ban_count: "INTEGER DEFAULT 0", appeal_state: "INTEGER DEFAULT 0", report_floor: "INTEGER DEFAULT 0",
    likes: "INTEGER DEFAULT 0", dislikes: "INTEGER DEFAULT 0", badge_penalty: "INTEGER DEFAULT 0", streak: "INTEGER DEFAULT 0",
    invite_code: "TEXT", ambassador: "INTEGER DEFAULT 0", chat_count: "INTEGER DEFAULT 0", last_active_day: "TEXT", restrict_until: "INTEGER DEFAULT 0", spam_chats: "INTEGER DEFAULT 0", spam_offenses: "INTEGER DEFAULT 0", menu_hidden: "INTEGER DEFAULT 0", inactive: "INTEGER DEFAULT 0", ad_day: "TEXT", ad_n: "INTEGER DEFAULT 0", last_ad: "INTEGER", remind_count: "INTEGER DEFAULT 0", last_remind: "INTEGER",
  });
  await addMissing("reports", { details: "TEXT", shot: "TEXT" });
  await addMissing("games", { kind: "TEXT DEFAULT 'ttt'", state: "TEXT" });
  await addMissing("recent", { gap: "INTEGER DEFAULT 15" });
  await env.DB.batch([env.DB.prepare("DROP TABLE IF EXISTS consent"), env.DB.prepare("DROP TABLE IF EXISTS pending_media")]);
  await env.DB.prepare("UPDATE users SET menu_hidden = 0 WHERE menu_hidden = 1").run();
  await env.DB.prepare("INSERT OR REPLACE INTO settings (key, value) VALUES ('schema_version', ?)").bind(CODE_VERSION).run();
  schemaReady = true;
}

// ---------------------------------------------------------------- Small helpers

const nowSec = () => Math.floor(Date.now() / 1000);
const sleep = (env, ms) => (env.SLEEP_FN ? env.SLEEP_FN(ms) : new Promise((r) => setTimeout(r, ms)));
const esc = (s) => String(s ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
const fmt = (ts) => (ts ? new Date((ts + IST_OFFSET) * 1000).toISOString().slice(0, 16).replace("T", " ") + " IST" : "never");
const dayKey = (ts) => new Date((ts + IST_OFFSET) * 1000).toISOString().slice(0, 10);
const startOfToday = (ts) => Math.floor((ts + IST_OFFSET) / 86400) * 86400 - IST_OFFSET;
const pct = (n, total) => (total ? Math.round((n * 100) / total) + "%" : "0%");

const adminIds = (env) =>
  String(env.ADMIN_IDS || "")
    .split(",")
    .map((s) => Number(s.trim()))
    .filter(Boolean);
// Owner = ADMIN_IDS (Cloudflare variable). Baaki admin/moderator DB mein (admins table), har ek ki alag permissions.
const PERMS = {
  posts: "📝 Posts",
  reports: "🚩 Reports",
  feedback: "💬 Feedback",
  ban_basic: "🔨 Ban (first)",
  ban_full: "⛔ Ban (full)",
  broadcast: "📢 Broadcast",
  settings: "⚙️ Settings",
  stats: "📊 Stats",
};
const MOD_PRESET = ["posts", "reports", "feedback", "ban_basic"];
let staffCache = { ts: 0, map: new Map() };
async function loadStaff(env, force) {
  if (!force && Date.now() - staffCache.ts < 15000) return;
  const rows = ((await env.DB.prepare("SELECT user_id, perms FROM admins").all()).results) || [];
  staffCache = { ts: Date.now(), map: new Map(rows.map((r) => [r.user_id, new Set(String(r.perms || "").split(",").filter(Boolean))])) };
}
const isOwner = (env, id) => adminIds(env).includes(id);
const isAdmin = (env, id) => isOwner(env, id) || staffCache.map.has(id); // owner ya koi bhi admin/moderator
const can = (env, id, perm) => isOwner(env, id) || !!(staffCache.map.get(id) && staffCache.map.get(id).has(perm));
const adminsWith = (env, perm) => [...new Set([...adminIds(env), ...[...staffCache.map].filter(([, ps]) => ps.has(perm)).map(([id]) => id)])];
const permLabels = (perms) => String(perms || "").split(",").filter((k) => PERMS[k]).map((k) => PERMS[k]).join(", ") || "none";

async function logAction(env, adminId, action, target, detail) {
  try {
    await env.DB.prepare("INSERT INTO admin_log (ts, admin_id, action, target, detail) VALUES (?, ?, ?, ?, ?)").bind(nowSec(), adminId, action, target ?? null, String(detail ?? "").slice(0, 200)).run();
  } catch (e) {
    console.log("log error", String(e));
  }
}

// Admin buttons: kaunsa button kis permission ka hai. Jo list mein nahi, wo sirf owner ke liye.
const ADM_RULES = [
  ["adm_close", "any"], ["adm_home", "any"],
  ["adm_dash", "stats"], ["adm_src", "stats"],
  ["adm_users", "reports"], ["adm_up_", "reports"], ["adm_banned", "reports"], ["adm_reports", "reports"], ["adm_u_", "reports"],
  ["adm_warn_", "reports"], ["adm_wcancel", "reports"], ["adm_wsend", "reports"], ["adm_dis_", "reports"], ["adm_apno_", "reports"],
  ["adm_fb", "feedback"], ["adm_fr_", "feedback"],
  ["adm_bcstop_", "broadcast"], ["adm_bc", "broadcast"], ["bc_", "broadcast"],
  ["adm_set", "settings"], ["adm_tog_", "settings"], ["adm_sweep", "settings"], ["adm_scanb", "settings"], ["adm_clrchats", "settings"],
  ["adm_ban_", "ban"], ["adm_unban_", "ban_full"], ["adm_apok_", "ban_full"],
];
function admAllowed(env, uid, data) {
  if (isOwner(env, uid)) return true;
  const rule = ADM_RULES.find(([prefix]) => data.startsWith(prefix));
  if (!rule) return false;
  const need = rule[1];
  if (need === "any") return isAdmin(env, uid);
  if (need === "ban") return can(env, uid, "ban_basic") || can(env, uid, "ban_full");
  return can(env, uid, need);
}
// Pehla ban (30 din) ban_basic se, baaki ban_full se
async function banRightError(env, adminId, targetId) {
  if (can(env, adminId, "ban_full")) return null;
  if (!can(env, adminId, "ban_basic")) return "You do not have permission to ban users.";
  const t = await env.DB.prepare("SELECT ban_count FROM users WHERE user_id = ?").bind(targetId).first();
  if (t && (t.ban_count || 0) >= 1) return "This user was banned before, so a longer ban is needed. Please ask the owner.";
  return null;
}

async function count(env, sql, ...args) {
  const r = await env.DB.prepare(sql).bind(...args).first();
  return r ? Object.values(r)[0] || 0 : 0;
}

// settings (maintenance, media switch) thodi der cache hoti hain
let settingsCache = null;
async function getSettings(env) {
  if (settingsCache && Date.now() - settingsCache.ts < 20000) return settingsCache.map;
  const { results } = await env.DB.prepare("SELECT key, value FROM settings").all();
  const map = {};
  for (const r of results) map[r.key] = r.value;
  settingsCache = { ts: Date.now(), map };
  return map;
}
async function setSetting(env, key, value) {
  await env.DB.prepare("INSERT OR REPLACE INTO settings (key, value) VALUES (?, ?)").bind(key, value).run();
  settingsCache = null;
}

// ---------------------------------------------------------------- Telegram API

const inactiveQueue = new Set();
async function flushInactive(env) {
  if (!inactiveQueue.size) return;
  const ids = [...inactiveQueue];
  inactiveQueue.clear();
  try {
    for (let i = 0; i < ids.length; i += 50) {
      const part = ids.slice(i, i + 50);
      await env.DB.prepare(`UPDATE users SET inactive = 1 WHERE (inactive = 0 OR inactive IS NULL) AND user_id IN (${part.map(() => "?").join(",")})`).bind(...part).run();
    }
  } catch (e) {
    console.log("flushInactive error", String(e));
  }
}
async function tg(env, method, payload) {
  try {
    const res = await fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/${method}`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(payload),
    });
    const j = await res.json();
    // User ne bot block kiya ya account delete ho gaya: yaad rakho (ek saath ek query me mark hoga)
    if (!j.ok && payload && typeof payload.chat_id === "number" && payload.chat_id > 0 && /bot was blocked by the user|user is deactivated/i.test(String(j.description || ""))) {
      inactiveQueue.add(payload.chat_id);
    }
    return j;
  } catch (e) {
    console.log("tg error", method, String(e));
    return { ok: false, description: String(e) };
  }
}

async function send(env, chatId, text, extra = {}) {
  if (extra.reply_markup === MAIN_KEYBOARD) {
    const kb = await pickKeyboard(env, chatId);
    if (kb) extra = { ...extra, reply_markup: kb };
    else {
      const { reply_markup, ...rest } = extra;
      extra = rest;
    }
  }
  let r = await tg(env, "sendMessage", { chat_id: chatId, text, ...extra });
  if (!r.ok && extra.parse_mode && /parse entities/i.test(r.description || "")) {
    const { parse_mode, ...rest } = extra;
    r = await tg(env, "sendMessage", { chat_id: chatId, text, ...rest });
  }
  if (!r.ok) console.log("sendMessage failed", chatId, r.description);
  return r;
}

// User ki halat ke hisaab se keyboard: chat me / search me / khaali. Menu hide kiya ho to null.
async function pickKeyboard(env, uid, ignoreHidden) {
  const r = await env.DB.prepare(
    "SELECT (SELECT menu_hidden FROM users WHERE user_id = ?1) AS h, EXISTS(SELECT 1 FROM chats WHERE user_id = ?1) AS c, EXISTS(SELECT 1 FROM queue WHERE user_id = ?1) AS q"
  ).bind(uid).first();
  if (r && r.c) return CHAT_KEYBOARD;
  if (r && r.q) return SEARCH_KEYBOARD;
  return IDLE_KEYBOARD;
}

async function editText(env, chatId, messageId, text, extra = {}) {
  let r = await tg(env, "editMessageText", { chat_id: chatId, message_id: messageId, text, ...extra });
  if (!r.ok && extra.parse_mode && /parse entities/i.test(r.description || "")) {
    const { parse_mode, ...rest } = extra;
    r = await tg(env, "editMessageText", { chat_id: chatId, message_id: messageId, text, ...rest });
  }
  return r;
}

async function sendMedia(env, chatId, kind, fileId, extra = {}) {
  const map = {
    photo: ["sendPhoto", "photo"],
    video: ["sendVideo", "video"],
    video_note: ["sendVideoNote", "video_note"],
    animation: ["sendAnimation", "animation"],
    sticker: ["sendSticker", "sticker"],
    document: ["sendDocument", "document"],
    voice: ["sendVoice", "voice"],
    audio: ["sendAudio", "audio"],
  };
  const m = map[kind];
  if (!m) return null;
  let r = await tg(env, m[0], { chat_id: chatId, [m[1]]: fileId, ...extra });
  if (!r.ok && extra.reply_parameters) r = await tg(env, m[0], { chat_id: chatId, [m[1]]: fileId });
  if (!r.ok) console.log(m[0], "failed", chatId, r.description);
  return r;
}

// ---- Reply support: dono chats ke message ids ka map (chat khatam hone par saaf)
async function replyExtra(env, msg, fromId) {
  const rid = msg.reply_to_message && msg.reply_to_message.message_id;
  if (!rid) return {};
  const row = await env.DB.prepare("SELECT other_mid FROM msg_map WHERE chat_id = ? AND mid = ?").bind(fromId, rid).first();
  if (!row) return {};
  return { reply_parameters: { message_id: row.other_mid, allow_sending_without_reply: true } };
}
async function rememberRelay(env, fromId, fromMid, toId, r) {
  const toMid = r && r.ok && r.result && r.result.message_id;
  if (!toMid || !fromMid) return;
  await env.DB.batch([
    env.DB.prepare("INSERT OR REPLACE INTO msg_map (chat_id, mid, other_mid) VALUES (?, ?, ?)").bind(fromId, fromMid, toMid),
    env.DB.prepare("INSERT OR REPLACE INTO msg_map (chat_id, mid, other_mid) VALUES (?, ?, ?)").bind(toId, toMid, fromMid),
  ]);
}

// ---------------------------------------------------------------- DB helpers

async function getProfile(env, id) {
  return await env.DB.prepare(
    "SELECT gender, age, language, waiting_nick, banned, ban_reason, ban_until, ban_count, appeal_state, report_floor, last_seen, likes, dislikes, badge_penalty, streak, last_active_day, restrict_until, spam_chats, spam_offenses, menu_hidden, ambassador, inactive, remind_count, ad_day, EXISTS(SELECT 1 FROM community_ok WHERE user_id = ?1) AS comm_ok, (SELECT partner_id FROM chats WHERE user_id = ?1) AS chat_partner, EXISTS(SELECT 1 FROM queue WHERE user_id = ?1) AS in_queue, (SELECT id FROM saved_requests WHERE to_id = ?1 AND kind = 'connect' AND status = 'shown' AND ts > ?2 ORDER BY id LIMIT 1) AS pending_req FROM users WHERE user_id = ?1"
  ).bind(id, nowSec() - 86400).first();
}

// Profile se hi sahi keyboard (extra DB call nahi). Menu hide hai to undefined.
const kbOf = (p) => (p && p.chat_partner ? CHAT_KEYBOARD : p && p.in_queue ? SEARCH_KEYBOARD : IDLE_KEYBOARD);

const isComplete = (p) => !!(p && p.gender && p.age && p.language);

async function setField(env, user, col, val) {
  if (!["gender", "age", "language", "username", "waiting_nick"].includes(col)) throw new Error("bad column");
  await env.DB.prepare("INSERT OR IGNORE INTO users (user_id, username, created_at) VALUES (?, ?, ?)")
    .bind(user.id, user.username ?? null, nowSec())
    .run();
  await env.DB.prepare(`UPDATE users SET ${col} = ? WHERE user_id = ?`).bind(val, user.id).run();
}

// Chhoti baatcheet ka state (underage report likhna, appeal likhna). 15 minute mein expire.
async function getState(env, id) {
  const r = await env.DB.prepare("SELECT kind, data, ts FROM user_state WHERE user_id = ?").bind(id).first();
  if (!r) return null;
  if (nowSec() - r.ts > 900) {
    await clearState(env, id);
    return null;
  }
  return r;
}
async function setState(env, id, kind, data) {
  await env.DB.prepare("INSERT OR REPLACE INTO user_state (user_id, kind, data, ts) VALUES (?, ?, ?, ?)").bind(id, kind, data || "", nowSec()).run();
}
async function clearState(env, id) {
  await env.DB.prepare("DELETE FROM user_state WHERE user_id = ?").bind(id).run();
}

function timeLeft(sec) {
  if (sec <= 60) return "less than a minute";
  const d = Math.floor(sec / 86400);
  const h = Math.floor((sec % 86400) / 3600);
  const m = Math.floor((sec % 3600) / 60);
  if (d) return `${d} day${d > 1 ? "s" : ""} ${h} hour${h !== 1 ? "s" : ""}`;
  if (h) return `${h} hour${h !== 1 ? "s" : ""} ${m} min`;
  return `${m} min`;
}

async function hasRecentReport(env, reporter, reported) {
  return !!(await env.DB.prepare("SELECT 1 AS x FROM reports WHERE reporter_id = ? AND reported_id = ? AND ts > ?").bind(reporter, reported, nowSec() - 86400).first());
}

async function getPartner(env, id) {
  const r = await env.DB.prepare("SELECT partner_id FROM chats WHERE user_id = ?").bind(id).first();
  return r ? r.partner_id : null;
}

async function inQueue(env, id) {
  return !!(await env.DB.prepare("SELECT 1 AS x FROM queue WHERE user_id = ?").bind(id).first());
}

async function getConsent(env, sender, receiver, cat) {
  const r = await env.DB.prepare("SELECT state FROM media_consent WHERE sender_id = ? AND receiver_id = ? AND cat = ?")
    .bind(sender, receiver, cat)
    .first();
  return r ? r.state : null;
}

async function setConsent(env, sender, receiver, cat, state) {
  await env.DB.prepare("INSERT OR REPLACE INTO media_consent (sender_id, receiver_id, cat, state) VALUES (?, ?, ?, ?)")
    .bind(sender, receiver, cat, state)
    .run();
}

// Chat khatam: chat rows hatao, gap lagao, media permissions reset karo
async function endChat(env, a, b) {
  await endChatCore(env, a, b);
  await Promise.all([menuForChat(env, a, false), menuForChat(env, b, false)]);
}
async function endChatCore(env, a, b) {
  await Promise.all([finalizeLinks(env, a), finalizeLinks(env, b)]);
  const t = nowSec();
  const min = cfg(env, "GAP_MIN_SECONDS");
  const max = Math.max(min, cfg(env, "GAP_MAX_SECONDS"));
  const gap = min + Math.floor(Math.random() * (max - min + 1));
  await env.DB.batch([
    env.DB.prepare("DELETE FROM chats WHERE user_id IN (?, ?)").bind(a, b),
    env.DB.prepare("DELETE FROM msg_map WHERE chat_id IN (?, ?)").bind(a, b),
    env.DB.prepare("INSERT OR REPLACE INTO recent (user_id, partner_id, ts, gap) VALUES (?, ?, ?, ?)").bind(a, b, t, gap),
    env.DB.prepare("INSERT OR REPLACE INTO recent (user_id, partner_id, ts, gap) VALUES (?, ?, ?, ?)").bind(b, a, t, gap),
    env.DB.prepare("DELETE FROM media_consent WHERE (sender_id = ? AND receiver_id = ?) OR (sender_id = ? AND receiver_id = ?)").bind(a, b, b, a),
    env.DB.prepare("DELETE FROM media_pending WHERE (sender_id = ? AND receiver_id = ?) OR (sender_id = ? AND receiver_id = ?)").bind(a, b, b, a),
    env.DB.prepare("UPDATE games SET status = 'done' WHERE status IN ('invite', 'active') AND ((p1 = ? AND p2 = ?) OR (p1 = ? AND p2 = ?))").bind(a, b, b, a),
    env.DB.prepare("DELETE FROM link_state WHERE user_id IN (?, ?)").bind(a, b),
  ]);
}

// ---------------------------------------------------------------- Badges, notices, saved partners

// Popularity (likes) aur Streak (lagatar din) ki seedhi: [kitna chahiye, naam]
const POP_TIERS = [[0, "Beginner"], [5, "Appreciated"], [15, "Likeable"], [30, "Friendly"], [75, "Popular"], [150, "Famous"], [300, "Superstar"], [500, "Icon"], [1000, "People's Choice"]];
const STREAK_TIERS = [[3, "Started"], [7, "Week Warrior"], [14, "Dedicated"], [30, "Unstoppable"], [60, "Elite"], [100, "Legendary"], [365, "Immortal"]];
function tierIndex(tiers, n) {
  let idx = -1;
  for (let k = 0; k < tiers.length; k++) if (n >= tiers[k][0]) idx = k;
  return idx;
}
// Report lagne par dikhne wala level max 2 neeche (asli likes kabhi kam nahi hote)
function badgeLevel(u) {
  const lvl = Math.max(0, tierIndex(POP_TIERS, (u && u.likes) || 0));
  return Math.max(0, lvl - ((u && u.badge_penalty) || 0));
}
const popName = (u) => POP_TIERS[badgeLevel(u)][1];
const badgeText = (u) => {
  const parts = ["🔰 " + popName(u)];
  const si = tierIndex(STREAK_TIERS, (u && u.streak) || 0);
  if (si >= 0) parts.push("🔥 " + STREAK_TIERS[si][1]);
  if (u && u.ambassador) parts.push("🤝 Ambassador");
  return parts.join(" · ");
};

// /profile me dikhne wali poori seedhi (✅ mil gaya, 🔒 baaki, next par tir)
function badgeLadderText(p) {
  const likes = (p && p.likes) || 0, streak = (p && p.streak) || 0;
  const lvl = badgeLevel(p);
  const lines = ["🔰 <b>Popularity</b> (likes from different users)"];
  POP_TIERS.forEach(([n, name], i) => {
    lines.push(`${i <= lvl ? "✅" : "🔒"} ${name} - ${n === 0 ? "start" : n + " likes"}${i === lvl + 1 ? "  ← next" : ""}`);
  });
  if (lvl + 1 < POP_TIERS.length) {
    const need = Math.max(0, POP_TIERS[lvl + 1][0] - likes);
    lines.push(`Your likes: ${likes}` + (need > 0 ? ` (${need} more for ${POP_TIERS[lvl + 1][1]})` : ""));
  } else lines.push(`Your likes: ${likes} - top badge! 🎉`);
  if (p && p.badge_penalty > 0) lines.push("(Your badge was lowered by reports. Keep getting likes to recover.)");
  lines.push("", "🔥 <b>Streak</b> (use the bot every day)");
  const si = tierIndex(STREAK_TIERS, streak);
  STREAK_TIERS.forEach(([n, name], i) => {
    lines.push(`${i <= si ? "✅" : "🔒"} ${name} - ${n} days${i === si + 1 ? "  ← next" : ""}`);
  });
  if (si + 1 < STREAK_TIERS.length) lines.push(`Your streak: ${streak} day(s) (${STREAK_TIERS[si + 1][0] - streak} more for ${STREAK_TIERS[si + 1][1]})`);
  else lines.push(`Your streak: ${streak} days - top badge! 🎉`);
  lines.push("Miss a day and your streak resets.");
  return lines.join("\n");
}

// Badge ki 2 pic (chhoti JPEG, code me hi). Pehli baar upload hoti hain, phir Telegram ki file_id yaad rakhi jati hai
const BADGE_IMG_POP = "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";
const BADGE_IMG_STK = "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAUEBAQEAwUEBAQGBQUGCA0ICAcHCBALDAkNExAUExIQEhIUFx0ZFBYcFhISGiMaHB4fISEhFBkkJyQgJh0gISD/2wBDAQUGBggHCA8ICA8gFRIVICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICD/wAARCAHgAeADASIAAhEBAxEB/8QAHAABAQABBQEAAAAAAAAAAAAAAAEHAgMFBggE/8QASRAAAQMDAgMFBQYDBQQJBQAAAQACAwQFEQYhEjFBByJRYXETFDKBkSNCUqGx0RViwSQzQ3LhFlN1ghc0NpKisrPC8AgmY3Px/8QAHAEBAAEFAQEAAAAAAAAAAAAAAAUBAgMEBgcI/8QANREAAgEDAwEECAYCAwEAAAAAAAECAwQRBSExEhNBUWEGIjJxgZGhsRRCwdHh8CNSQ2LxJP/aAAwDAQACEQMRAD8A87IoigieyVFEQZKiiIMlRREGSooiDJUURBkqKIgyVFEQZKiiIMlRREGSooiDJUURBkqKIgyVFEQZKiiIMlRREGSooiDJUURBkqKIgyVFEQZKiiIMlRREGSooiDJUURBkqKIgyVFEQZKiiIMlRREGSooiDJUURBkZTKiKuChcplREwC5TKiJgFymVETALlMqImAXKZURMAuUyoiYBcplREwC5TKiJgFymVETALlMqImAXKZURMAuUyoiYBcplREwC5TKiJgFymVETALlMqImAXKZURMAuUyoiYBcplREwC5TKiJgFymVETALlMqImAXKZURMAuUyoiYBcplREwC5TKiJgFymVETALlMqImAXKZURMAItKKuAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwDUi0omAakWlEwAiZTKqUCJlMoAiZTKAImUygCJlMoAiZTKAImUygCJlMoAiZTKAImUygCJlMoAiZTKAImUygCJlMoAi1RsfLI2ONpe9xwGtGST5BZP012KalvNPHW3aVlio5PhM7eOVw8RHkbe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9rCe9FKPBzTsfXmutoqptPKKPfk9R6c7TNGa49jTXgN09ewAGPc/EL3fySc279DzXf23C/afkEddE+vphuJoh9oB4kDZ3qF4dzhZD0Z2t6m0l7OjfKLramnBoqslwaP5Hc2H0W5Tue6ZglS/1PZFq1FR3GESQVDZB1wdx5EdFz0VU17RgrA9h1noTWzmyW65u0/eTzhqHiNxPg1/wvHkTldvNx1LYnCKtpTXw9Johwvx48PI/JbqxJZiYHlbMyaZhjmvmmrGxjcroz9fWhtOS6oe2UDeMxODh5YwuEk1Ff70Hfwu3OpqYfFVVWzQPHw+qdJTJ3e5agpaKF01RUMjYOrjgLpU2o7vf5XwWGncyMfFUyjAA8QD+pWPb7rXRFgqnuut0n1RdIz/AHFKfsmHwL+WP8uVizVnapqTU8L6CN7bVaTyoaPutIx993N/zWGdaEPNmSMJMyXqDtD0vpGokjoCzU9939pO5+aeF3hkfF6DAWFNR6rvuq7ka693B9TINmM+FkQ8GtGwC4JFoVKsp8mxGKiVFEWIyZKiiIMlRREGSooiDJUURBkqKIgyVFEQZKiiIMlRREGSooiDJUURBkqKIgyEUymUKFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQFRTKZQGoOIIIO4XetM9rGtdLmGGlu0lVQxnvUdV9pG4dRvuPquh5TKuTcd0UaT5My3Lt4q6mWSeg0nb6SoI+zkld7YsPU/CMrH171xqrUT3Ou97qahrj/dh/AweXC3Awut5TKulUnL2mWqEVwi5KKZTKxl5UUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBUUymUBEURVBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQFRREBUURAVFEQBFMplVLSoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCoplMoCIiKpTIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZCIiDIREQZP/2Q==";
function b64Blob(b64) {
  const bin = atob(b64);
  const arr = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) arr[i] = bin.charCodeAt(i);
  return new Blob([arr], { type: "image/jpeg" });
}
async function sendBadgeAlbum(env, chatId) {
  try {
    const st = await getSettings(env);
    if (st.badge_fid_pop && st.badge_fid_stk) {
      const r = await tg(env, "sendMediaGroup", { chat_id: chatId, media: [{ type: "photo", media: st.badge_fid_pop }, { type: "photo", media: st.badge_fid_stk }] });
      if (r && r.ok) return;
      await setSetting(env, "badge_fid_pop", "");
      await setSetting(env, "badge_fid_stk", "");
    }
    const fd = new FormData();
    fd.append("chat_id", String(chatId));
    fd.append("media", JSON.stringify([{ type: "photo", media: "attach://pop" }, { type: "photo", media: "attach://stk" }]));
    fd.append("pop", b64Blob(BADGE_IMG_POP), "popularity.jpg");
    fd.append("stk", b64Blob(BADGE_IMG_STK), "streak.jpg");
    const res = await fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/sendMediaGroup`, { method: "POST", body: fd });
    const j = await res.json();
    if (j && j.ok && Array.isArray(j.result) && j.result.length === 2) {
      const fid = (m) => m.photo && m.photo.length ? m.photo[m.photo.length - 1].file_id : "";
      const a = fid(j.result[0]), b = fid(j.result[1]);
      if (a && b) { await setSetting(env, "badge_fid_pop", a); await setSetting(env, "badge_fid_stk", b); }
    }
  } catch (e) {
    console.log("badge album error", String(e));
  }
}

// User kisi aur chat mein hai to message rok lo, chat khatam hone par milega
async function notify(env, userId, text, exceptPartner) {
  const partner = await getPartner(env, userId);
  if (partner && partner !== exceptPartner) {
    await env.DB.prepare("INSERT INTO notices (user_id, text, ts) VALUES (?, ?, ?)").bind(userId, text, nowSec()).run();
    return;
  }
  return send(env, userId, text, { reply_markup: MAIN_KEYBOARD });
}

const reqKb = (prefix, id) => ({ inline_keyboard: [[{ text: "✅ Accept", callback_data: `${prefix}_acc_${id}` }, { text: "❌ Decline", callback_data: `${prefix}_dec_${id}` }]] });

async function savedCount(env, id) {
  return count(env, "SELECT COUNT(*) FROM saved_partners WHERE user_id = ?", id);
}
async function isSaved(env, id, pid) {
  return !!(await env.DB.prepare("SELECT 1 AS x FROM saved_partners WHERE user_id = ? AND partner_id = ?").bind(id, pid).first());
}
async function isBlocked(env, by, who) {
  return !!(await env.DB.prepare("SELECT 1 AS x FROM blocks WHERE user_id = ? AND blocked_id = ?").bind(by, who).first());
}
async function requestedToday(env, from, to) {
  return (await count(env, "SELECT COUNT(*) FROM saved_requests WHERE from_id = ? AND to_id = ? AND ts > ?", from, to, nowSec() - 86400)) > 0;
}
async function defaultName(env, id) {
  const names = new Set((await env.DB.prepare("SELECT nickname FROM saved_partners WHERE user_id = ?").bind(id).all()).results.map((r) => r.nickname));
  let k = names.size + 1;
  while (names.has(`Partner ${k}`)) k++;
  return `Partner ${k}`;
}

// Chat khatam hone ke baad: ruke hue updates aur connect requests dikhao
async function deliverPending(env, userId) {
  const t = nowSec();
  const notes = (await env.DB.prepare("SELECT text FROM notices WHERE user_id = ? ORDER BY id LIMIT 10").bind(userId).all()).results;
  const reqs = (await env.DB.prepare("SELECT id FROM saved_requests WHERE to_id = ? AND kind = 'connect' AND status = 'pending' AND ts > ? ORDER BY id LIMIT 5").bind(userId, t - 86400).all()).results;
  const total = notes.length + reqs.length;
  if (!total) return;
  if (total > 1) await send(env, userId, `📬 You have ${total} pending updates.`);
  if (notes.length) {
    await env.DB.prepare("DELETE FROM notices WHERE user_id = ?").bind(userId).run();
    await send(env, userId, notes.map((n) => n.text).join("\n\n"), { reply_markup: MAIN_KEYBOARD });
  }
  for (const r of reqs) {
    await env.DB.prepare("UPDATE saved_requests SET status = 'shown' WHERE id = ?").bind(r.id).run();
    await send(env, userId, "🔗 Your saved partner wants to chat with you. Accept?", { reply_markup: reqKb("cn", r.id) });
  }
}

// Connect request ka jawab diye bina aage nahi badh sakte
async function blockedByPending(env, userId, chatId) {
  const r = await env.DB.prepare("SELECT id FROM saved_requests WHERE to_id = ? AND kind = 'connect' AND status = 'shown' AND ts > ? ORDER BY id LIMIT 1").bind(userId, nowSec() - 86400).first();
  if (!r) return false;
  await send(env, chatId, "🔗 Please accept or decline this request first.", { reply_markup: reqKb("cn", r.id) });
  return true;
}

async function sweepRequests(env) {
  const t = nowSec();
  await env.DB.prepare("UPDATE saved_requests SET status = 'expired' WHERE status IN ('pending', 'shown') AND ts < ?").bind(t - 86400).run();
  await env.DB.prepare("DELETE FROM notices WHERE ts < ?").bind(t - 3 * 86400).run();
}

async function onSavePressed(env, userId, chatId) {
  const partnerId = await getPartner(env, userId);
  const kb = { reply_markup: MAIN_KEYBOARD };
  if (!partnerId) return send(env, chatId, "You are not in an active chat to save a partner.", kb);
  if (await isSaved(env, userId, partnerId)) return send(env, chatId, "This partner is already in your saved list.", kb);
  if ((await savedCount(env, userId)) >= MAX_SAVED) return send(env, chatId, `Your saved list is full (${MAX_SAVED}). Remove someone first.`, kb);
  if ((await isBlocked(env, partnerId, userId)) || (await savedCount(env, partnerId)) >= MAX_SAVED) {
    return send(env, chatId, "The save request could not be sent.", kb);
  }
  if (await requestedToday(env, userId, partnerId)) return send(env, chatId, "You already sent a request to this partner today.", kb);
  const r = await env.DB.prepare("INSERT INTO saved_requests (from_id, to_id, kind, ts, status) VALUES (?, ?, 'save', ?, 'shown') RETURNING id").bind(userId, partnerId, nowSec()).first();
  await send(env, partnerId, "💾 Your chat partner wants to save you. Accept?", { reply_markup: reqKb("sv", r.id) });
  return send(env, chatId, "💾 Save request sent. Waiting for your partner's reply...", kb);
}

async function showSaved(env, userId, chatId) {
  const { results } = await env.DB.prepare("SELECT partner_id, nickname FROM saved_partners WHERE user_id = ?").bind(userId).all();
  if (!results.length) return send(env, chatId, "You don't have any saved partners yet.", { reply_markup: MAIN_KEYBOARD });
  const rows = results.map((r) => [{ text: r.nickname || "Saved Partner", callback_data: `view_saved_${r.partner_id}` }]);
  return send(env, chatId, `📂 **Your Saved Partners** (${results.length}/${MAX_SAVED})\nSelect one below:`, { reply_markup: { inline_keyboard: rows }, parse_mode: "Markdown" });
}

// ---------------------------------------------------------------- Likes / dislikes

async function applyRating(env, ratedId, v) {
  const before = await env.DB.prepare("SELECT likes, badge_penalty FROM users WHERE user_id = ?").bind(ratedId).first();
  const likes = await count(env, "SELECT COUNT(DISTINCT rater_id) FROM ratings WHERE rated_id = ? AND v = 1", ratedId);
  const dislikes = await count(env, "SELECT COUNT(DISTINCT rater_id) FROM ratings WHERE rated_id = ? AND v = -1", ratedId);
  let pen = (before && before.badge_penalty) || 0;
  if (v === 1 && pen > 0 && likes % 5 === 0) pen -= 1; // achhe behaviour se badge wapas
  await env.DB.prepare("UPDATE users SET likes = ?, dislikes = ?, badge_penalty = ? WHERE user_id = ?").bind(likes, dislikes, pen, ratedId).run();
  if (v === 1) {
    const old = (before && before.likes) || 0;
    const oi = tierIndex(POP_TIERS, old), ni = tierIndex(POP_TIERS, likes);
    if (ni > oi && ni >= 1) await notify(env, ratedId, `🔰 You earned the ${POP_TIERS[ni][1]} badge! People liked chatting with you. Check /profile to see what's next.`);
  }
}

// ---------------------------------------------------------------- Link verification and spam

const LINK_EMOJI = ["🚗", "🐶", "🍎", "⚽", "🌙", "🎵", "🚀", "🏠"];

function hasLink(msg) {
  const ents = msg.entities || [];
  if (ents.some((e) => ["url", "text_link", "mention", "text_mention"].includes(e.type))) return true;
  return /(https?:\/\/|www\.|t\.me\/|\b[a-z0-9-]{2,}\.(com|net|org|io|me|in|xyz|co|app|link|ly|gg)\b|@[a-z0-9_]{4,})/i.test(msg.text || "");
}

async function sendChallenge(env, userId, chatId, text) {
  const target = LINK_EMOJI[Math.floor(Math.random() * LINK_EMOJI.length)];
  const decoys = LINK_EMOJI.filter((e) => e !== target).sort(() => Math.random() - 0.5).slice(0, 3);
  const opts = [target, ...decoys].sort(() => Math.random() - 0.5);
  await env.DB.prepare("UPDATE link_state SET pending = ?, target = ? WHERE user_id = ?").bind(text, target, userId).run();
  return send(env, chatId, `🔒 Quick check before sending a link.\nTap the ${target}`, {
    reply_markup: { inline_keyboard: [opts.map((e) => ({ text: e, callback_data: `lv_${LINK_EMOJI.indexOf(e)}` }))] },
  });
}

async function handleLinkMessage(env, userId, chatId, partnerId, text) {
  await env.DB.prepare("INSERT OR IGNORE INTO link_state (user_id) VALUES (?)").bind(userId).run();
  const ls = await env.DB.prepare("SELECT * FROM link_state WHERE user_id = ?").bind(userId).first();
  if (ls.flagged) return send(env, chatId, "🚫 Links are blocked for you in this chat.", { reply_markup: MAIN_KEYBOARD });
  if (ls.verified && ls.links_left > 0) {
    await send(env, partnerId, text);
    const left = ls.links_left - 1;
    const sent = ls.sent + 1;
    await env.DB.prepare("UPDATE link_state SET links_left = ?, verified = ?, sent = ?, flagged = ? WHERE user_id = ?").bind(left, left > 0 ? 1 : 0, sent, sent >= 6 ? 1 : 0, userId).run();
    return;
  }
  return sendChallenge(env, userId, chatId, text);
}

// Chat khatam: link spam wali chat ginti mein aati hai, saaf chat se ginti reset
async function finalizeLinks(env, id) {
  const ls = await env.DB.prepare("SELECT flagged FROM link_state WHERE user_id = ?").bind(id).first();
  if (!ls || !ls.flagged) {
    await env.DB.prepare("UPDATE users SET spam_chats = 0 WHERE user_id = ? AND spam_chats > 0").bind(id).run();
    return;
  }
  const u = await env.DB.prepare("SELECT spam_chats FROM users WHERE user_id = ?").bind(id).first();
  const n = ((u && u.spam_chats) || 0) + 1;
  if (n >= 7 + (id % 4)) return applySpamPenalty(env, id); // 7 se 10 chats lagatar
  await env.DB.prepare("UPDATE users SET spam_chats = ? WHERE user_id = ?").bind(n, id).run();
}

// 1st = 24h, 2nd = 24h, 3rd = 5-10 din, 4th+ = 1-3 mahine (bot random chunta hai). Permanent nahi.
async function applySpamPenalty(env, id) {
  const u = await env.DB.prepare("SELECT spam_offenses FROM users WHERE user_id = ?").bind(id).first();
  const n = ((u && u.spam_offenses) || 0) + 1;
  const rnd = (lo, hi) => lo + Math.floor(Math.random() * (hi - lo + 1));
  const secs = n <= 2 ? 86400 : n === 3 ? rnd(5, 10) * 86400 : rnd(30, 90) * 86400;
  await env.DB.prepare("UPDATE users SET restrict_until = ?, spam_offenses = ?, spam_chats = 0 WHERE user_id = ?").bind(nowSec() + secs, n, id).run();
  await env.DB.prepare("DELETE FROM queue WHERE user_id = ?").bind(id).run();
  await send(env, id, `🚫 You have been restricted for link spam.\nTime left: ${timeLeft(secs)}\nPlease follow the rules.`);
}

async function expireRestrictions(env) {
  const { results } = await env.DB.prepare("SELECT user_id FROM users WHERE restrict_until > 0 AND restrict_until <= ? LIMIT 20").bind(nowSec()).all();
  for (const r of results) {
    await env.DB.prepare("UPDATE users SET restrict_until = 0 WHERE user_id = ?").bind(r.user_id).run();
    await send(env, r.user_id, "✅ Your restriction has ended. Please follow the rules to avoid another one.");
  }
}

// ---------------------------------------------------------------- Tic-Tac-Toe

const WIN_LINES = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7], [2, 5, 8], [0, 4, 8], [2, 4, 6]];
const SYM = { X: "❌", O: "⭕", "-": "⬜" };
const TURN_SECONDS = 30;

function winnerOf(b) {
  for (const [x, y, z] of WIN_LINES) if (b[x] !== "-" && b[x] === b[y] && b[x] === b[z]) return b[x];
  return null;
}
const getGame = (env, id) => env.DB.prepare("SELECT * FROM games WHERE id = ?").bind(id).first();

function boardKb(g, forUser) {
  const mine = g.status === "active" && g.turn === forUser;
  const rows = [];
  for (let r = 0; r < 3; r++) {
    const row = [];
    for (let c = 0; c < 3; c++) {
      const i = r * 3 + c;
      row.push({ text: SYM[g.board[i]], callback_data: g.board[i] === "-" && mine ? `g_mv_${g.id}_${i}` : `g_wait_${g.id}` });
    }
    rows.push(row);
  }
  if (g.status === "done") rows.push([{ text: "🔁 Rematch", callback_data: `g_re_${g.id}` }]);
  return { inline_keyboard: rows };
}
// Telegram buttons message ki chaudai ke barabar failte hain. Chhota text = chhota board.
// Is liye text ke neeche ek khaali (invisible) lambi line jodte hain taaki board bada dikhe. Chhota/bada karna ho to 34 badlo.
const GAME_PAD = "\u2800".repeat(34);
function gameText(g, forUser, note) {
  if (g.status === "done") return `🎮 Tic-Tac-Toe\n${note || "Game over."}\n${GAME_PAD}`;
  const you = g.xid === forUser ? "❌" : "⭕";
  return `🎮 Tic-Tac-Toe\nYou are ${you}\n${g.turn === forUser ? `Your turn (${TURN_SECONDS}s)` : "Partner's turn"}\n${GAME_PAD}`;
}
const GAME_NAMES = { ttt: "Tic-Tac-Toe", rps: "Rock Paper Scissors", dab: "Dots and Boxes" };
const gameState = (g) => { try { return JSON.parse(g.state || "{}") || {}; } catch (e) { return {}; } };
const textFor = (g, uid, note) => (g.kind === "rps" ? rpsText(g, uid, note) : g.kind === "dab" ? dabText(g, uid, note) : gameText(g, uid, note));
const kbForGame = (g, uid) => (g.kind === "rps" ? rpsKb(g, uid) : g.kind === "dab" ? dabKb(g, uid) : boardKb(g, uid));

async function renderGame(env, g, notes) {
  await Promise.all(
    [[g.p1, g.m1], [g.p2, g.m2]].map(([uid, mid]) => (mid ? editText(env, uid, mid, textFor(g, uid, notes && notes[uid]), { reply_markup: kbForGame(g, uid) }) : null))
  );
}

async function finishGameNotes(env, g, notes) {
  g.status = "done";
  await env.DB.prepare("UPDATE games SET status = 'done', board = ?, state = ? WHERE id = ?").bind(g.board, g.state || null, g.id).run();
  await renderGame(env, g, notes);
}
const bothNotes = (g, text) => ({ [g.p1]: text, [g.p2]: text });

// ================= Rock Paper Scissors: best of 3, draw = round dobara (max 5 round), 20 second ka round =================
const RPS_SECONDS = 20;
const RPS_MAX_ROUNDS = 5;
const RPS_EMOJI = { R: "🪨", P: "📄", S: "✂️" };
const RPS_BEATS = { R: "S", P: "R", S: "P" }; // key, value ko haraata hai

function rpsLastLine(last, me1) {
  if (last.res === "miss1" || last.res === "miss2") {
    const iMissed = (last.res === "miss1") === me1;
    return iMissed ? "Last round: you did not pick in time. Partner won the round." : "Last round: your partner did not pick in time. You won the round.";
  }
  const mine = me1 ? last.a : last.b;
  const theirs = me1 ? last.b : last.a;
  const out = last.res === "draw" ? "Draw, the round is replayed" : (last.res === "p1") === me1 ? "You won the round" : "Partner won the round";
  return `Last round: You ${RPS_EMOJI[mine]} vs ${RPS_EMOJI[theirs]} Partner. ${out}.`;
}
function rpsText(g, uid, note) {
  const st = gameState(g);
  const me1 = uid === g.p1;
  const mw = (me1 ? st.w1 : st.w2) || 0;
  const ow = (me1 ? st.w2 : st.w1) || 0;
  const lastLine = st.last ? "\n" + rpsLastLine(st.last, me1) : "";
  if (g.status === "done") return `🎮 Rock Paper Scissors\n${note || "Game over."}\nFinal score: You ${mw} – ${ow} Partner${lastLine}\n${GAME_PAD}`;
  const mine = me1 ? st.pk1 : st.pk2;
  const theirs = me1 ? st.pk2 : st.pk1;
  const status = mine ? `You chose ${RPS_EMOJI[mine]}. Waiting for your partner...` : theirs ? `Your partner has chosen. Your move! (${RPS_SECONDS}s)` : `Choose your move! (${RPS_SECONDS}s)`;
  return `✊ Rock Paper Scissors${lastLine}\nRound ${(st.n || 0) + 1} · first to 2 wins\nYou ${mw} – ${ow} Partner\n${status}\n${GAME_PAD}`;
}
function rpsKb(g, uid) {
  if (g.status === "done") return { inline_keyboard: [[{ text: "🔁 Rematch", callback_data: `g_re_${g.id}` }]] };
  const st = gameState(g);
  if (uid === g.p1 ? st.pk1 : st.pk2) return { inline_keyboard: [] }; // chun liya, ab buttons nahi
  return { inline_keyboard: [[
    { text: "🪨 Rock", callback_data: `rps_${g.id}_R` },
    { text: "📄 Paper", callback_data: `rps_${g.id}_P` },
    { text: "✂️ Scissors", callback_data: `rps_${g.id}_S` },
  ]] };
}
function scheduleRoundTimer(env, id, stamp) {
  if (!env.__wait || env.NO_TIMERS) return;
  env.__wait((async () => {
    await sleep(env, RPS_SECONDS * 1000);
    const g = await getGame(env, id);
    if (g && g.status === "active" && g.kind === "rps" && g.turn_ts === stamp) await expireRound(env, g);
  })());
}
async function rpsAfterRound(env, g, st) {
  const now = nowSec();
  g.state = JSON.stringify(st);
  if (st.w1 >= 2 || st.w2 >= 2 || (st.n || 0) >= RPS_MAX_ROUNDS) {
    const win = st.w1 > st.w2 ? 1 : st.w2 > st.w1 ? 2 : 0;
    const notes = {};
    for (const uid of [g.p1, g.p2]) notes[uid] = win === 0 ? "🤝 It's a draw!" : (win === 1) === (uid === g.p1) ? "🏆 You win!" : "😔 Your partner wins.";
    return finishGameNotes(env, g, notes);
  }
  await env.DB.prepare("UPDATE games SET state = ?, turn_ts = ?, last_act = ?, miss1 = ?, miss2 = ? WHERE id = ?").bind(g.state, now, now, g.miss1 || 0, g.miss2 || 0, g.id).run();
  g.turn_ts = now;
  g.last_act = now;
  await renderGame(env, g);
  scheduleRoundTimer(env, g.id, now);
}
async function rpsResolve(env, g, st) {
  const a = st.pk1;
  const b = st.pk2;
  let res = "draw";
  if (a !== b) {
    if (RPS_BEATS[a] === b) { res = "p1"; st.w1 = (st.w1 || 0) + 1; }
    else { res = "p2"; st.w2 = (st.w2 || 0) + 1; }
  }
  st.n = (st.n || 0) + 1;
  st.last = { a, b, res };
  st.pk1 = st.pk2 = null;
  g.miss1 = 0;
  g.miss2 = 0;
  return rpsAfterRound(env, g, st);
}
// 20 second me dono ne nahi chuna: match band. Ek ne chuna: doosre ka round gaya, lagatar 2 round miss = game band.
async function expireRound(env, g) {
  const st = gameState(g);
  if (!st.pk1 && !st.pk2) return finishGameNotes(env, g, bothNotes(g, "⌛ Match closed: nobody played."));
  const missedP1 = !st.pk1;
  const col = missedP1 ? "miss1" : "miss2";
  const misses = (g[col] || 0) + 1;
  if (misses >= 2) return finishGameNotes(env, g, bothNotes(g, "⌛ Game ended (a player stopped responding)."));
  if (missedP1) st.w2 = (st.w2 || 0) + 1;
  else st.w1 = (st.w1 || 0) + 1;
  st.n = (st.n || 0) + 1;
  st.last = { a: st.pk1, b: st.pk2, res: missedP1 ? "miss1" : "miss2" };
  st.pk1 = st.pk2 = null;
  g[col] = misses;
  g[missedP1 ? "miss2" : "miss1"] = 0;
  return rpsAfterRound(env, g, st);
}
async function onRpsPick(env, userId, answer, data) {
  const parts = data.split("_");
  let g = await getGame(env, Number(parts[1]));
  const pick = parts[2];
  if (!g || (g.p1 !== userId && g.p2 !== userId)) return answer("This game is not available.");
  if (g.kind !== "rps" || g.status !== "active") return answer("This game has ended.");
  if (!RPS_EMOJI[pick]) return answer();
  if (nowSec() - g.turn_ts >= RPS_SECONDS) {
    await expireRound(env, g);
    g = await getGame(env, g.id);
    return answer(g.status === "active" ? "Time was up for that round. Choose again!" : "Time was up. The game has ended.");
  }
  const st = gameState(g);
  const me1 = userId === g.p1;
  if (me1 ? st.pk1 : st.pk2) return answer("You already chose. Wait for your partner.");
  if (me1) st.pk1 = pick;
  else st.pk2 = pick;
  const now = nowSec();
  await answer();
  if (st.pk1 && st.pk2) return rpsResolve(env, g, st);
  g.state = JSON.stringify(st);
  g.last_act = now;
  await env.DB.prepare(`UPDATE games SET state = ?, last_act = ?, ${me1 ? "miss1" : "miss2"} = 0 WHERE id = ?`).bind(g.state, now, g.id).run();
  return renderGame(env, g);
}

// ================= Dots and Boxes: 4x4 dots = 3x3 boxes, box complete = extra turn, zyada boxes = winner =================
const DAB_H = (ri, ci) => ri * 3 + ci; // 12 aadi (horizontal) lines
const DAB_V = (ri, ci) => 12 + ri * 4 + ci; // 12 khadi (vertical) lines
function dabApply(board, boxes, idx, player) {
  const e = board.split("");
  e[idx] = player;
  const bx = boxes.split("");
  let got = 0;
  for (let b = 0; b < 9; b++) {
    if (bx[b] !== "0") continue;
    const br = Math.floor(b / 3);
    const bc = b % 3;
    const edges = [DAB_H(br, bc), DAB_H(br + 1, bc), DAB_V(br, bc), DAB_V(br, bc + 1)];
    if (edges.every((i) => e[i] !== "0")) { bx[b] = player; got++; }
  }
  return { board: e.join(""), boxes: bx.join(""), got, over: !e.includes("0") };
}
function dabCounts(boxes) {
  let a = 0;
  let b = 0;
  for (const x of boxes) { if (x === "1") a++; else if (x === "2") b++; }
  return [a, b];
}
function dabText(g, uid, note) {
  const st = gameState(g);
  const [c1, c2] = dabCounts(st.boxes || "000000000");
  const me1 = uid === g.p1;
  const mine = me1 ? c1 : c2;
  const theirs = me1 ? c2 : c1;
  if (g.status === "done") return `🔲 Dots and Boxes\n${note || "Game over."}\nBoxes: You ${mine} – ${theirs} Partner\n${GAME_PAD}`;
  const extra = st.extraTs && st.extraTs === g.turn_ts && g.turn === uid;
  const turn = g.turn === uid ? (extra ? `🎉 Box! Move again (${TURN_SECONDS}s)` : `Your turn (${TURN_SECONDS}s)`) : "Partner's turn";
  return `🔲 Dots and Boxes\nYou are ${me1 ? "🔵" : "🟠"} · Boxes: You ${mine} – ${theirs} Partner\n${turn}\n${GAME_PAD}`;
}
function dabKb(g, uid) {
  const boxes = gameState(g).boxes || "000000000";
  const mine = g.status === "active" && g.turn === uid;
  const edge = (idx) => {
    const v = g.board[idx];
    if (v === "1") return { text: "🟦", callback_data: `g_wait_${g.id}` };
    if (v === "2") return { text: "🟧", callback_data: `g_wait_${g.id}` };
    return { text: "▫️", callback_data: mine ? `dab_${g.id}_${idx}` : `g_wait_${g.id}` };
  };
  const rows = [];
  for (let r = 0; r < 7; r++) {
    const row = [];
    for (let c = 0; c < 7; c++) {
      if (r % 2 === 0 && c % 2 === 0) row.push({ text: "●", callback_data: `g_wait_${g.id}` });
      else if (r % 2 === 0) row.push(edge(DAB_H(r / 2, (c - 1) / 2)));
      else if (c % 2 === 0) row.push(edge(DAB_V((r - 1) / 2, c / 2)));
      else {
        const o = boxes[((r - 1) / 2) * 3 + (c - 1) / 2];
        row.push({ text: o === "1" ? "🔵" : o === "2" ? "🟠" : "·", callback_data: `g_wait_${g.id}` });
      }
    }
    rows.push(row);
  }
  if (g.status === "done") rows.push([{ text: "🔁 Rematch", callback_data: `g_re_${g.id}` }]);
  return { inline_keyboard: rows };
}
async function onDabMove(env, userId, answer, data) {
  const parts = data.split("_");
  let g = await getGame(env, Number(parts[1]));
  if (!g || (g.p1 !== userId && g.p2 !== userId)) return answer("This game is not available.");
  if (g.kind !== "dab" || g.status !== "active") return answer("This game has ended.");
  if (nowSec() - g.turn_ts >= TURN_SECONDS) {
    await passTurn(env, g);
    g = await getGame(env, g.id);
    if (g.status !== "active") return answer("The game has ended.");
  }
  if (g.turn !== userId) return answer("It is not your turn.");
  const idx = Number(parts[2]);
  if (!(idx >= 0 && idx <= 23) || g.board[idx] !== "0") return answer("That line is already drawn.");
  const me = userId === g.p1 ? "1" : "2";
  const st = gameState(g);
  const r = dabApply(g.board, st.boxes || "000000000", idx, me);
  g.board = r.board;
  st.boxes = r.boxes;
  await answer();
  if (r.over) {
    g.state = JSON.stringify(st);
    const [c1, c2] = dabCounts(st.boxes);
    const notes = {};
    for (const uid of [g.p1, g.p2]) {
      const mine = uid === g.p1 ? c1 : c2;
      const theirs = uid === g.p1 ? c2 : c1;
      notes[uid] = mine > theirs ? `🏆 You win ${mine}–${theirs}!` : `😔 Your partner wins ${theirs}–${mine}.`;
    }
    return finishGameNotes(env, g, notes);
  }
  const now = nowSec();
  const other = userId === g.p1 ? g.p2 : g.p1;
  const next = r.got > 0 ? userId : other; // box bana to dobara aapki bari
  st.extraTs = r.got > 0 ? now : null;
  g.state = JSON.stringify(st);
  const col = me === "1" ? "miss1" : "miss2";
  await env.DB.prepare(`UPDATE games SET board = ?, state = ?, turn = ?, turn_ts = ?, last_act = ?, ${col} = 0 WHERE id = ?`).bind(g.board, g.state, next, now, now, g.id).run();
  Object.assign(g, { turn: next, turn_ts: now, last_act: now, [col]: 0 });
  await renderGame(env, g);
  return scheduleTurnTimer(env, g.id, now);
}

// ================= Game chunna (menu) =================
async function onGameChoose(env, userId, edit, answer, data) {
  const kind = data.split("_")[1];
  if (!GAME_NAMES[kind]) return answer();
  const partnerId = await getPartner(env, userId);
  await answer();
  if (!partnerId) return edit("You are not in an active chat.");
  const existing = await env.DB.prepare("SELECT id FROM games WHERE status IN ('invite', 'active') AND ((p1 = ?1 AND p2 = ?2) OR (p1 = ?2 AND p2 = ?1)) LIMIT 1").bind(userId, partnerId).first();
  if (existing) return edit("A game is already running or waiting for a reply.");
  const id = await createInvite(env, userId, partnerId, kind);
  await send(env, partnerId, `🎮 Your partner wants to play ${GAME_NAMES[kind]}. Accept?`, { reply_markup: reqKb("g", id) });
  return edit(`🎮 Invite sent for ${GAME_NAMES[kind]}. Waiting for your partner...`);
}

async function createInvite(env, a, b, kind = "ttt") {
  const t = nowSec();
  const r = await env.DB.prepare("INSERT INTO games (p1, p2, board, xid, turn, status, last_act, turn_ts, kind) VALUES (?, ?, '---------', ?, ?, 'invite', ?, ?, ?) RETURNING id").bind(a, b, a, a, t, t, kind).first();
  return r.id;
}

async function hideMenu(env, userId, chatId) {
  // Menu chhupana Telegram ka apna keyboard icon karta hai, bot kuch hide nahi karta
  return send(env, chatId, "ℹ️ To hide or show the menu, tap the keyboard icon next to the message box. The menu stays there and opens again anytime.");
}
async function showMenu(env, userId, chatId) {
  return send(env, chatId, "✅ Menu refreshed.", { reply_markup: await pickKeyboard(env, userId, true) });
}

async function handlePlay(env, userId, chatId) {
  const kb = { reply_markup: MAIN_KEYBOARD };
  const partnerId = await getPartner(env, userId);
  if (!partnerId) return send(env, chatId, "You are not in an active chat. Start a chat first, then tap Play Game.", kb);
  const existing = await env.DB.prepare("SELECT id FROM games WHERE status IN ('invite', 'active') AND ((p1 = ?1 AND p2 = ?2) OR (p1 = ?2 AND p2 = ?1)) LIMIT 1").bind(userId, partnerId).first();
  if (existing) return send(env, chatId, "A game is already running or waiting for a reply.", kb);
  return send(env, chatId, "🎮 Choose a game to play with your partner:", {
    reply_markup: { inline_keyboard: [
      [{ text: "❌⭕ Tic-Tac-Toe", callback_data: "gm_ttt" }],
      [{ text: "✊ Rock Paper Scissors", callback_data: "gm_rps" }],
      [{ text: "🔲 Dots and Boxes", callback_data: "gm_dab" }],
    ] },
  });
}

function scheduleTurnTimer(env, id, stamp) {
  if (!env.__wait || env.NO_TIMERS) return;
  env.__wait((async () => { await sleep(env, 28000); await expireTurn(env, id, stamp); })());
}

async function launchGame(env, id) {
  const g = await getGame(env, id);
  const kind = g.kind || "ttt";
  const first = Math.random() < 0.5 ? g.p1 : g.p2; // pehli chal random
  const t = nowSec();
  let board = g.board;
  let state = null;
  if (kind === "rps") state = JSON.stringify({ n: 0, w1: 0, w2: 0, pk1: null, pk2: null, last: null });
  if (kind === "dab") {
    board = "0".repeat(24);
    state = JSON.stringify({ boxes: "0".repeat(9) });
  }
  await env.DB.prepare("UPDATE games SET status = 'active', xid = ?, turn = ?, board = ?, state = ?, last_act = ?, turn_ts = ?, miss1 = 0, miss2 = 0 WHERE id = ?").bind(first, first, board, state, t, t, id).run();
  Object.assign(g, { status: "active", xid: first, turn: first, board, state, last_act: t, turn_ts: t, miss1: 0, miss2: 0 });
  const [r1, r2] = await Promise.all([
    send(env, g.p1, textFor(g, g.p1), { reply_markup: kbForGame(g, g.p1) }),
    send(env, g.p2, textFor(g, g.p2), { reply_markup: kbForGame(g, g.p2) }),
  ]);
  g.m1 = (r1.result && r1.result.message_id) || null;
  g.m2 = (r2.result && r2.result.message_id) || null;
  await env.DB.prepare("UPDATE games SET m1 = ?, m2 = ? WHERE id = ?").bind(g.m1, g.m2, id).run();
  if (kind === "rps") scheduleRoundTimer(env, id, t);
  else scheduleTurnTimer(env, id, t);
}

async function finishGame(env, g, winSym, reason) {
  g.status = "done";
  await env.DB.prepare("UPDATE games SET status = 'done', board = ? WHERE id = ?").bind(g.board, g.id).run();
  const notes = {};
  for (const uid of [g.p1, g.p2]) {
    if (reason === "inactive") notes[uid] = "⌛ Game ended (no response).";
    else if (!winSym) notes[uid] = "🤝 It's a draw!";
    else notes[uid] = (uid === g.xid) === (winSym === "X") ? "🏆 You won!" : "😔 Your partner won.";
  }
  await renderGame(env, g, notes);
}

// 30 second mein chal nahi chali: turn samne wale ko. Ek khiladi 3 baar chuka ya 60 second kuch nahi hua to game band.
async function passTurn(env, g) {
  const now = nowSec();
  const col = g.turn === g.p1 ? "miss1" : "miss2";
  const misses = (g[col] || 0) + 1;
  if (misses >= 3 || now - g.last_act >= 55) return finishGame(env, g, null, "inactive");
  const other = g.turn === g.p1 ? g.p2 : g.p1;
  await env.DB.prepare(`UPDATE games SET turn = ?, turn_ts = ?, ${col} = ? WHERE id = ?`).bind(other, now, misses, g.id).run();
  g.turn = other; g.turn_ts = now; g[col] = misses;
  await renderGame(env, g);
  scheduleTurnTimer(env, g.id, now);
}
async function expireTurn(env, id, stamp) {
  const g = await getGame(env, id);
  if (!g || g.status !== "active" || g.turn_ts !== stamp) return;
  return passTurn(env, g);
}
async function sweepGames(env) {
  const t = nowSec();
  await env.DB.prepare("UPDATE games SET status = 'done' WHERE status = 'invite' AND last_act < ?").bind(t - 600).run();
  const { results } = await env.DB.prepare("SELECT * FROM games WHERE status = 'active' AND last_act < ? LIMIT 5").bind(t - 90).all();
  for (const g of results) await finishGame(env, g, null, "inactive");
}

async function onGameCallback(env, cq, userId, chatId, mid, edit, answer, data) {
  if (data.startsWith("gm_")) return onGameChoose(env, userId, edit, answer, data);
  if (data.startsWith("rps_")) return onRpsPick(env, userId, answer, data);
  if (data.startsWith("dab_")) return onDabMove(env, userId, answer, data);
  const parts = data.split("_");
  const kind = parts[1];
  let g = await getGame(env, Number(parts[2]));
  if (!g || (g.p1 !== userId && g.p2 !== userId)) return answer("This game is not available.");

  if (kind === "acc" || kind === "dec") {
    if (g.status !== "invite" || g.p2 !== userId) return answer("This invite is no longer valid.");
    if (kind === "dec") {
      await env.DB.prepare("UPDATE games SET status = 'done' WHERE id = ?").bind(g.id).run();
      await answer();
      await edit("You declined the game.");
      return send(env, g.p1, "🎮 Your partner declined the game.");
    }
    if ((await getPartner(env, userId)) !== g.p1) {
      await env.DB.prepare("UPDATE games SET status = 'done' WHERE id = ?").bind(g.id).run();
      return answer("The chat has ended.");
    }
    await answer();
    await edit("🎮 Game accepted. Good luck!");
    return launchGame(env, g.id);
  }

  if (g.status === "active" && g.kind !== "rps" && nowSec() - g.turn_ts >= TURN_SECONDS && (kind === "wait" || kind === "mv")) {
    await passTurn(env, g);
    g = await getGame(env, g.id);
  }

  if (kind === "wait") return answer(g.status === "done" ? "Game over." : "Wait for your turn.");

  if (kind === "mv") {
    if (g.kind && g.kind !== "ttt") return answer();
    if (g.status !== "active") return answer("This game has ended.");
    if (g.turn !== userId) return answer("It is not your turn.");
    const i = Number(parts[3]);
    if (!(i >= 0 && i <= 8) || g.board[i] !== "-") return answer("That square is taken.");
    const sym = g.xid === userId ? "X" : "O";
    g.board = g.board.slice(0, i) + sym + g.board.slice(i + 1);
    const w = winnerOf(g.board);
    const now = nowSec();
    await answer();
    if (w || !g.board.includes("-")) return finishGame(env, g, w, "end");
    const other = g.p1 === userId ? g.p2 : g.p1;
    const col = g.p1 === userId ? "miss1" : "miss2";
    await env.DB.prepare(`UPDATE games SET board = ?, turn = ?, turn_ts = ?, last_act = ?, ${col} = 0 WHERE id = ?`).bind(g.board, other, now, now, g.id).run();
    Object.assign(g, { turn: other, turn_ts: now, last_act: now, [col]: 0 });
    await renderGame(env, g);
    return scheduleTurnTimer(env, g.id, now);
  }

  if (kind === "re") {
    if (g.status !== "done") return answer();
    const other = g.p1 === userId ? g.p2 : g.p1;
    if ((await getPartner(env, userId)) !== other) return answer("The chat has ended.");
    const existing = await env.DB.prepare("SELECT id FROM games WHERE status IN ('invite', 'active') AND ((p1 = ?1 AND p2 = ?2) OR (p1 = ?2 AND p2 = ?1)) LIMIT 1").bind(userId, other).first();
    if (existing) return answer("A rematch is already pending.");
    await answer("Rematch request sent.");
    const id = await createInvite(env, userId, other, g.kind || "ttt");
    return send(env, other, `🎮 Your partner wants a rematch of ${GAME_NAMES[g.kind || "ttt"]}. Accept?`, { reply_markup: reqKb("g", id) });
  }
  return answer();
}

// ---------------------------------------------------------------- Matching

// userId queue mein hona chahiye. Sirf apne se PEHLE se wait kar rahe user ko uthata hai
// (isse do log ek doosre ko ek saath uthane ki koshish mein atakte nahi), phir khud ko queue se hatata hai.
async function claimPair(env, userId, strict = false) {
  const now = nowSec();
  const partner = await env.DB.prepare(
    `DELETE FROM queue WHERE user_id = (
       SELECT q.user_id FROM queue q JOIN users u ON u.user_id = q.user_id, (SELECT ts AS mts FROM queue WHERE user_id = ?1) m
       WHERE q.user_id != ?1
         AND COALESCE(u.inactive, 0) = 0
         AND (q.ts < m.mts OR (q.ts = m.mts AND q.user_id < ?1))
         AND q.user_id NOT IN (SELECT partner_id FROM recent WHERE user_id = ?1 AND ts + gap > ?2)
         AND q.user_id NOT IN (SELECT user_id FROM recent WHERE partner_id = ?1 AND ts + gap > ?2)
         AND q.user_id NOT IN (SELECT blocked_id FROM blocks WHERE user_id = ?1)
         AND q.user_id NOT IN (SELECT user_id FROM blocks WHERE blocked_id = ?1)
         AND (?3 = 0 OR u.language IS NULL OR u.language = 'Any' OR (SELECT language FROM users WHERE user_id = ?1) IN ('Any', u.language))
       ORDER BY q.ts - (CASE WHEN COALESCE(u.likes, 0) >= 20 THEN 20 WHEN COALESCE(u.likes, 0) >= 5 THEN 10 ELSE 0 END) + MIN(COALESCE(u.dislikes, 0), 20), q.user_id LIMIT 1
     ) RETURNING user_id, ts`
  ).bind(userId, now, strict ? 1 : 0).first();
  if (!partner) return null;

  const self = await env.DB.prepare("DELETE FROM queue WHERE user_id = ? RETURNING user_id").bind(userId).first();
  if (!self) {
    // kisi aur ne humein pehle hi match kar diya, partner ko uski purani jagah par wapas daalo
    await env.DB.prepare("INSERT OR IGNORE INTO queue (user_id, ts) VALUES (?, ?)").bind(partner.user_id, partner.ts).run();
    return null;
  }

  const a = userId;
  const b = partner.user_id;
  await env.DB.batch([
    env.DB.prepare("INSERT OR REPLACE INTO chats (user_id, partner_id) VALUES (?, ?)").bind(a, b),
    env.DB.prepare("INSERT OR REPLACE INTO chats (user_id, partner_id) VALUES (?, ?)").bind(b, a),
    env.DB.prepare("DELETE FROM recent WHERE user_id IN (?, ?)").bind(a, b),
    env.DB.prepare("DELETE FROM link_state WHERE user_id IN (?, ?)").bind(a, b),
    env.DB.prepare("UPDATE users SET chat_count = COALESCE(chat_count, 0) + 1 WHERE user_id IN (?, ?)").bind(a, b),
    env.DB.prepare("INSERT INTO daily_stats (day, chats) VALUES (?, 1) ON CONFLICT(day) DO UPDATE SET chats = chats + 1").bind(dayKey(now)),
  ]);
  return b;
}

async function announceMatch(env, a, b, title) {
  const [pa, pb] = await Promise.all([getProfile(env, a), getProfile(env, b)]);
  const head = title || "**Connected with a stranger.** Say hello! 👋";
  const msgFor = (me, other) => {
    const hello = me && badgeLevel(me) >= 1 ? `⭐ Welcome back, 🔰 ${popName(me)} user!\n` : "";
    return `Partner badge: ${badgeText(other)}\n${hello}${head}\nUse the buttons below to control the chat.`;
  };
  const chatKb = (pid) => ({ inline_keyboard: [[{ text: "⏭ Next", callback_data: `act_next_${pid}` }, { text: "⛔ Stop", callback_data: `act_stop_${pid}` }]] });
  const kbFor = () => MAIN_KEYBOARD; // chat wala keyboard (Next / Stop / Save / Play)
  const [ra, rb] = await Promise.all([
    send(env, a, msgFor(pa, pb), { reply_markup: kbFor(pa, b), parse_mode: "Markdown" }),
    send(env, b, msgFor(pb, pa), { reply_markup: kbFor(pb, a), parse_mode: "Markdown" }),
  ]);
  if ((ra && !ra.ok && GONE_RE.test(ra.description || "")) || (rb && !rb.ok && GONE_RE.test(rb.description || ""))) {
    await endChatCore(env, a, b);
    await flushInactive(env);
    if (ra && ra.ok) await partnerLeftNotice(env, a);
    if (rb && rb.ok) await partnerLeftNotice(env, b);
    return;
  }
  await Promise.all([menuForChat(env, a, true), menuForChat(env, b, true)]);
  try { await creditReferrals(env, a, b); } catch (e) { console.log("referral error", String(e)); }
}

// ---------------------------------------------------------------- Atki hui chats (partner ne bot block / account delete kiya ya chhod kar chala gaya)
const GONE_RE = /bot was blocked by the user|user is deactivated/i;
const STALE_CHAT_SECONDS = 12 * 3600; // dono 12 ghante se chup hon to chat band
async function partnerLeftNotice(env, id, text) {
  await send(env, id, text || "Your partner has left the chat. The chat has ended.\n\nPress Find Partner to meet someone new.", { reply_markup: MAIN_KEYBOARD });
  await menuForChat(env, id, false);
}
// Message partner ko nahi gaya kyunki usne bot block / account delete kiya: chat band karo, bhejne wale ko batao
async function partnerGone(env, userId, partnerId, r) {
  if (!r || r.ok || !GONE_RE.test(String(r.description || ""))) return false;
  await endChatCore(env, userId, partnerId);
  await flushInactive(env);
  await partnerLeftNotice(env, userId);
  return true;
}
// probe=true (admin button): chat ke dono users ko chupke "typing" bhej kar check karo. probe=false (cron): sirf database dekh kar.
async function sweepStaleChats(env, { limit = 5, probe = false } = {}) {
  const t = nowSec();
  const idleCut = t - (probe ? 600 : STALE_CHAT_SECONDS);
  const rows = ((await env.DB.prepare(
    `SELECT c.user_id AS a, c.partner_id AS b, COALESCE(ua.inactive, 0) AS ia, COALESCE(ub.inactive, 0) AS ib, COALESCE(ua.last_seen, 0) AS sa, COALESCE(ub.last_seen, 0) AS sb
     FROM chats c LEFT JOIN users ua ON ua.user_id = c.user_id LEFT JOIN users ub ON ub.user_id = c.partner_id
     WHERE c.user_id < c.partner_id
       AND (COALESCE(ua.inactive, 0) = 1 OR COALESCE(ub.inactive, 0) = 1 OR (COALESCE(ua.last_seen, 0) < ?1 AND COALESCE(ub.last_seen, 0) < ?1))
     ORDER BY MAX(COALESCE(ua.last_seen, 0), COALESCE(ub.last_seen, 0)) LIMIT ?2`
  ).bind(idleCut, limit).all()).results) || [];
  const ping = async (id) => {
    const res = await tg(env, "sendChatAction", { chat_id: id, action: "typing" });
    return !res.ok && GONE_RE.test(String(res.description || ""));
  };
  let ended = 0;
  for (const r of rows) {
    let goneA = r.ia === 1;
    let goneB = r.ib === 1;
    if (probe && !goneA && !goneB) {
      const [pa, pb] = await Promise.all([ping(r.a), ping(r.b)]);
      goneA = pa;
      goneB = pb;
    }
    const idle = t - Math.max(r.sa, r.sb) > STALE_CHAT_SECONDS;
    if (!goneA && !goneB && !idle) continue;
    await endChatCore(env, r.a, r.b);
    ended++;
    if (goneA || goneB) {
      if (!goneA) await partnerLeftNotice(env, r.a);
      if (!goneB) await partnerLeftNotice(env, r.b);
    } else {
      const txt = "This chat ended because it was inactive for a long time.\n\nPress Find Partner to meet someone new.";
      await Promise.all([partnerLeftNotice(env, r.a, txt), partnerLeftNotice(env, r.b, txt)]);
    }
  }
  await flushInactive(env);
  return { checked: rows.length, ended, limit };
}
async function clearStuckChats(env, adminId) {
  const before = Math.floor((await count(env, "SELECT COUNT(*) FROM chats")) / 2);
  const res = await sweepStaleChats(env, { limit: 6, probe: true });
  const after = Math.floor((await count(env, "SELECT COUNT(*) FROM chats")) / 2);
  await logAction(env, adminId, "clear-chats", null, `closed ${res.ended}`);
  const more = res.checked >= res.limit;
  return send(env, adminId, `🧹 Checked ${res.checked} suspicious chats, closed ${res.ended}.\nActive chats: ${before} → ${after}.${more ? "\nThere may be more. Tap to continue." : "\nDone."}`, more
    ? { reply_markup: { inline_keyboard: [[{ text: "🧹 Continue", callback_data: "adm_clrchats" }]] } }
    : {});
}

// Cron: queue mein atke hue log (gap khatam hone ke baad) ko jod deta hai
async function runMatcher(env) {
  await ensureSchema(env);
  const { results } = await env.DB.prepare("SELECT user_id FROM queue ORDER BY ts LIMIT 15").all();
  for (const r of results) {
    if (!(await inQueue(env, r.user_id))) continue;
    const partner = await claimPair(env, r.user_id);
    if (partner) await announceMatch(env, r.user_id, partner);
  }
}

async function searchPartner(env, userId, chatId, pre) {
  const reply = (text, extra) => send(env, chatId, text, extra);
  const profile = pre || (await getProfile(env, userId));
  if (!isComplete(profile)) {
    return reply("Please complete your profile first by typing /start");
  }
  if (profile.pending_req) {
    return reply("🔗 Please accept or decline this request first.", { reply_markup: reqKb("cn", profile.pending_req) });
  }
  if (profile.chat_partner) {
    return reply(`You are already in a chat. Use /stop or ${BTN_NEXT}.`);
  }
  if (profile.in_queue) {
    return reply("Already searching...");
  }

  // Queue me daalna aur "Searching" message ek saath, taaki user ko jawab jaldi dikhe
  await Promise.all([
    env.DB.prepare("INSERT OR IGNORE INTO queue (user_id, ts) VALUES (?, ?)").bind(userId, nowSec()).run(),
    reply("🔍 **Searching for a partner...** Please wait.", { parse_mode: "Markdown", reply_markup: SEARCH_KEYBOARD }),
  ]);
  const partner = await claimPair(env, userId, true); // pehle same language wale ko try
  if (partner) {
    return announceMatch(env, userId, partner);
  }
  if (!(await inQueue(env, userId))) return; // kisi aur ne humein match kar diya, wahi message bhej dega

  // Same language ka thoda intezaar, phir kisi se bhi. Queue me koi aur nahi hai to intezaar bekaar hai.
  const others = await count(env, "SELECT COUNT(*) FROM queue WHERE user_id != ?", userId);
  if (others > 0) {
    const waitMs = Number(env.LANG_WAIT_MS ?? 800); // env LANG_WAIT_MS se badlo, 0 = bilkul intezaar nahi
    if (waitMs > 0) await sleep(env, waitMs);
    if (await inQueue(env, userId)) {
      let p2 = await claimPair(env, userId, true);
      if (!p2 && (await inQueue(env, userId))) p2 = await claimPair(env, userId, false);
      if (p2) return announceMatch(env, userId, p2);
    }
  }

  // Agar abhi gap chal raha hai (pichle partner se), to gap khatam hote hi ek baar aur try karo
  const rec = await env.DB.prepare("SELECT ts, gap FROM recent WHERE user_id = ?").bind(userId).first();
  if (rec) {
    const remaining = rec.ts + (rec.gap || 15) - nowSec();
    if (remaining > 0 && remaining <= 20) {
      await sleep(env, (remaining + 1) * 1000);
      if (await inQueue(env, userId)) {
        const p = await claimPair(env, userId);
        if (p) await announceMatch(env, userId, p);
      }
    }
  }
}

// ---------------------------------------------------------------- Stop / Next / Feedback

function feedbackKeyboard(partnerId, withSearch) {
  const rows = [
    [{ text: "👍 Like", callback_data: `lk_${partnerId}` }, { text: "👎 Dislike", callback_data: `dl_${partnerId}` }],
    [{ text: "⚠️ Report", callback_data: `rpt_${partnerId}` }],
  ];
  if (withSearch) rows.push([{ text: "Search New Partner", callback_data: "action_search" }]);
  return { inline_keyboard: rows };
}

async function sendFeedback(env, chatId, partnerId, withSearch) {
  const r = await send(env, chatId, FEEDBACK_TEXT, { reply_markup: feedbackKeyboard(partnerId, withSearch) });
  if (env.__wait && !env.NO_TIMERS) env.__wait(maybeShowAd(env, chatId));
  return r;
}

// ---------------------------------------------------------------- Ads (AdsGram)
// Sirf chat khatam hone ke baad, user ko din me max 2 ad (3 ghante ke gap se), aur sirf jab user kisi chat ya queue me na ho.
// Admin Settings me ON/OFF (default OFF). Secret: ADSGRAM_TOKEN. Block ID: env ADSGRAM_BLOCK (default 67297).
const AD_PER_DAY_DEFAULT = 2; // admin button se 1 se 12 tak badal sakte hain
const AD_PER_DAY_MAX = 12;
const AD_GAP_SECONDS = 2 * 3600; // do ad ke beech kam se kam 2 ghante (isliye din me max 12)
const adsPerDay = (st) => Math.min(AD_PER_DAY_MAX, Math.max(1, Number(st && st.ads_per_day) || AD_PER_DAY_DEFAULT));
async function maybeShowAd(env, userId) {
  try {
    if (!env.ADSGRAM_TOKEN) return;
    const st = await getSettings(env);
    if (st.ads_on !== "1") return;
    await sleep(env, 2500); // agar user turant Next dabaye to naye chat me ad na aaye
    const row = await env.DB.prepare(
      "SELECT banned, ad_day, ad_n, last_ad, EXISTS(SELECT 1 FROM chats WHERE user_id = ?1) AS c, EXISTS(SELECT 1 FROM queue WHERE user_id = ?1) AS q FROM users WHERE user_id = ?1"
    ).bind(userId).first();
    if (!row || row.banned || row.c || row.q) return;
    const today = dayKey(nowSec());
    const shownToday = row.ad_day === today ? row.ad_n || 0 : 0;
    if (shownToday >= adsPerDay(st)) return;
    if (row.last_ad && nowSec() - row.last_ad < AD_GAP_SECONDS) return;
    const block = String(env.ADSGRAM_BLOCK || "67297").replace(/^bot-/, "");
    const ctl = new AbortController();
    const timer = setTimeout(() => ctl.abort(), 4000);
    let ad;
    try {
      const res = await fetch(`https://api.adsgram.ai/advbot?tgid=${encodeURIComponent(userId)}&blockid=${encodeURIComponent(block)}&language=en&token=${encodeURIComponent(env.ADSGRAM_TOKEN)}`, { signal: ctl.signal });
      if (!res.ok) return;
      ad = await res.json();
    } finally {
      clearTimeout(timer);
    }
    if (!ad || !ad.text_html || !ad.click_url) return;
    const rows = [[{ text: ad.button_name || "Open", url: ad.click_url }]];
    if (ad.reward_url && ad.button_reward_name) rows.push([{ text: ad.button_reward_name, url: ad.reward_url }]);
    const common = { chat_id: userId, parse_mode: "HTML", protect_content: true, reply_markup: { inline_keyboard: rows } };
    const r = ad.image_url
      ? await tg(env, "sendPhoto", { ...common, photo: ad.image_url, caption: ad.text_html })
      : await tg(env, "sendMessage", { ...common, text: ad.text_html, disable_web_page_preview: true });
    if (r && r.ok) await env.DB.prepare("UPDATE users SET ad_day = ?, ad_n = ?, last_ad = ? WHERE user_id = ?").bind(today, shownToday + 1, nowSec(), userId).run();
  } catch (e) {
    console.log("ad error", String(e));
  }
}

async function stopChat(env, userId, chatId, pre) {
  const profile = pre || (await getProfile(env, userId)) || {};
  if (profile.in_queue) {
    await Promise.all([
      env.DB.prepare("DELETE FROM queue WHERE user_id = ?").bind(userId).run(),
      send(env, chatId, "Search stopped.", { reply_markup: IDLE_KEYBOARD }),
    ]);
    return;
  }
  const partnerId = profile.chat_partner || null;
  if (!partnerId) {
    return send(env, chatId, "You are not in an active chat.", { reply_markup: MAIN_KEYBOARD });
  }
  await endChat(env, userId, partnerId);

  await Promise.all([
    (async () => {
      await send(env, chatId, "**You stopped the chat.**\nType /search to find a new partner.", { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
      await sendFeedback(env, chatId, partnerId, false);
      await deliverPending(env, userId);
    })(),
    (async () => {
      await send(env, partnerId, "**Your partner stopped the chat.**\nType /search to find a new partner.", { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
      await sendFeedback(env, partnerId, userId, true);
      await deliverPending(env, partnerId);
    })(),
  ]);
}

async function nextPartner(env, userId, chatId, pre) {
  const partnerId = ((pre || (await getProfile(env, userId))) || {}).chat_partner || null;
  if (partnerId) {
    await endChat(env, userId, partnerId);
    await Promise.all([
      (async () => {
        await send(env, chatId, "**You skipped your partner.**\nLooking for a new partner...", { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
        await sendFeedback(env, chatId, partnerId, false);
        await deliverPending(env, userId);
      })(),
      (async () => {
        await send(env, partnerId, "**Your partner skipped the chat.**\nType /search to find a new partner.", { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
        await sendFeedback(env, partnerId, userId, true);
        await deliverPending(env, partnerId);
      })(),
    ]);
  }
  await env.DB.prepare("DELETE FROM queue WHERE user_id = ?").bind(userId).run();
  return searchPartner(env, userId, chatId);
}

const banNotice = (until) =>
  until ? `🚫 You have been banned from using this bot.\nTime left: ${timeLeft(until - nowSec())}` : "🚫 You have been banned from using this bot.\nThis ban is permanent.";

// Ban ladder: 1st = 30 din, 2nd = 1 saal, 3rd = permanent. Return: { until, label }
async function banUser(env, id, reason) {
  const t = nowSec();
  const u = await env.DB.prepare("SELECT ban_count FROM users WHERE user_id = ?").bind(id).first();
  const n = ((u && u.ban_count) || 0) + 1;
  const days = BAN_LADDER_DAYS[n - 1];
  const until = days ? t + days * 86400 : null;
  const label = days === 30 ? "30 days" : days === 365 ? "1 year" : "permanent";

  // jinhone report kiya tha unhe baad mein batayenge
  const reporters = (await env.DB.prepare("SELECT DISTINCT reporter_id FROM reports WHERE reported_id = ? AND ts > ?").bind(id, t - 30 * 86400).all()).results.slice(0, 10);

  await env.DB.prepare("UPDATE users SET banned = 1, ban_reason = ?, ban_until = ?, ban_count = ?, appeal_state = 0, report_floor = ? WHERE user_id = ?")
    .bind(reason, until, n, t, id)
    .run();
  await env.DB.prepare("DELETE FROM queue WHERE user_id = ?").bind(id).run();
  await clearState(env, id);
  const partnerId = await getPartner(env, id);
  if (partnerId) {
    await endChat(env, id, partnerId);
    await send(env, partnerId, "**Your partner stopped the chat.**\nType /search to find a new partner.", { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
  }
  await send(env, id, banNotice(until), { reply_markup: APPEAL_KB });
  for (const r of reporters) {
    if (r.reporter_id !== id) await send(env, r.reporter_id, "✅ Action was taken on a report you made. Thank you for keeping the community safe.");
  }
  return { until, label };
}

async function liftBan(env, id, message) {
  await env.DB.prepare("UPDATE users SET banned = 0, ban_reason = NULL, ban_until = NULL, appeal_state = 0 WHERE user_id = ?").bind(id).run();
  await clearState(env, id);
  if (message) await send(env, id, message);
}

async function unbanUser(env, id) {
  await liftBan(env, id, "Your access to this bot has been restored. Type /start to continue.");
}

// Jin users ka ban time khatam ho gaya unhe wapas laata hai (cron)
async function expireBans(env) {
  const { results } = await env.DB.prepare("SELECT user_id FROM users WHERE banned = 1 AND ban_until IS NOT NULL AND ban_until <= ? LIMIT 20").bind(nowSec()).all();
  for (const r of results) {
    await liftBan(env, r.user_id, "Your ban has ended and you can use the bot again. Please follow the rules to avoid another ban. Type /start to continue.");
  }
}

// Report record karta hai. Return: "ok", "dup" ya "self"
// Underage report ginti mein nahi aati, wo seedha owner ke paas jaati hai.
async function recordReport(env, reporter, reported, reason, extra = {}) {
  if (reporter === reported) return "self";
  const t = nowSec();
  if (await hasRecentReport(env, reporter, reported)) return "dup";
  await env.DB.prepare("INSERT INTO reports (reporter_id, reported_id, reason, ts, details, shot) VALUES (?, ?, ?, ?, ?, ?)")
    .bind(reporter, reported, reason, t, extra.details ?? null, extra.shot ?? null)
    .run();
  if (reason === REASONS.ua) return "ok";

  const target = await getProfile(env, reported);
  if (!target || target.banned || isAdmin(env, reported)) return "ok";
  const since = Math.max(t - 7 * 86400, target.report_floor || 0);
  const distinct = await count(env, "SELECT COUNT(DISTINCT reporter_id) FROM reports WHERE reported_id = ? AND ts > ? AND reason != ?", reported, since, REASONS.ua);

  if (distinct === cfg(env, "WARN_AFTER_REPORTS")) {
    await env.DB.prepare("UPDATE users SET badge_penalty = MIN(2, COALESCE(badge_penalty, 0) + 1), streak = 0 WHERE user_id = ?").bind(reported).run();
  }
  if (distinct >= cfg(env, "AUTO_BAN_REPORTS")) {
    const res = await banUser(env, reported, `Auto-ban: reported by ${distinct} users`);
    await logAction(env, 0, "auto-ban", reported, `${distinct} reporters, ${res.label}`);
    for (const a of adminsWith(env, "reports")) {
      await send(env, a, `<b>Auto-ban</b>\nUser <code>${reported}</code> was banned (${res.label}) after reports from ${distinct} different users.\nOpen /user ${reported} to review or unban.`, { parse_mode: "HTML" });
    }
  } else if (distinct >= cfg(env, "WARN_AFTER_REPORTS")) {
    await send(env, reported, `⚠️ Warning: a report was made against you (reason: ${reason}).\nPlease follow the community rules. Repeated reports can lead to a ban.`);
  }
  return "ok";
}

// Underage report: likha hua text (zaroori) + screenshot (optional), seedha owner ko
async function finishUaReport(env, reporterId, d, shot) {
  await clearState(env, reporterId);
  const res = await recordReport(env, reporterId, d.target, REASONS.ua, { details: d.text, shot: shot ? shot[1] : null });
  if (res !== "ok") {
    return send(env, reporterId, "You have already reported this user today. Thank you.", { reply_markup: MAIN_KEYBOARD });
  }
  for (const a of adminsWith(env, "reports")) {
    await send(env, a, [
      "<b>⚠️ Underage report</b>",
      `Reported user: <code>${d.target}</code>`,
      `Reporter: <code>${reporterId}</code>`,
      "",
      esc(d.text),
    ].join("\n"), {
      parse_mode: "HTML",
      reply_markup: { inline_keyboard: [
        [{ text: "Ban user", callback_data: `adm_ban_${d.target}` }, { text: "⚠️ Warn", callback_data: `adm_warn_${d.target}` }, { text: "Dismiss", callback_data: `adm_dis_${d.target}` }],
        [{ text: "View user", callback_data: `adm_u_${d.target}` }],
      ] },
    });
    if (shot) await sendMedia(env, a, shot[0], shot[1]);
  }
  return send(env, reporterId, "✅ Report received. Our team will review it. Thank you.", { reply_markup: MAIN_KEYBOARD });
}

const SKIP_KB = { inline_keyboard: [[{ text: "Skip", callback_data: "rpt_skip" }]] };

async function handleUaReport(env, msg, st) {
  const chatId = msg.chat.id;
  const userId = msg.from.id;
  let d = {};
  try { d = JSON.parse(st.data || "{}"); } catch (e) {}
  if (!d.target) {
    await clearState(env, userId);
    return;
  }
  if (d.stage === "text") {
    const text = (msg.text || "").trim();
    const min = cfg(env, "MIN_REPORT_TEXT");
    if (text.length < min) {
      return send(env, chatId, `Please write a little more detail (at least ${min} characters, you wrote ${text.length}). Send /cancel to stop.`);
    }
    await setState(env, userId, "ua", JSON.stringify({ target: d.target, stage: "shot", text }));
    return send(env, chatId, "Got it. If you have a screenshot as proof, send it now (optional).", { reply_markup: SKIP_KB });
  }
  let shot = null;
  if (msg.photo && msg.photo.length) shot = ["photo", msg.photo[msg.photo.length - 1].file_id];
  else if (msg.document && /^image\//.test(msg.document.mime_type || "")) shot = ["document", msg.document.file_id];
  if (!shot) return send(env, chatId, "Please send a photo, or tap Skip.", { reply_markup: SKIP_KB });
  return finishUaReport(env, userId, d, shot);
}

// ---------------------------------------------------------------- Community channel

const COMMUNITY_URL_DEFAULT = "https://t.me/anonymuscht"; // env COMMUNITY_URL se badal sakte ho

// Profile poori hone par aur har /start par: pyara message + Join Community button
const comm_ok_already = (p) => !!(p && p.comm_ok);
async function sendCommunity(env, chatId) {
  const url = env.COMMUNITY_URL || COMMUNITY_URL_DEFAULT;
  return send(
    env,
    chatId,
    `🎉 You're all set!\n\nWelcome to the Nexus family 💜\nJoin our community for new features, tips and fun polls. It's totally optional, and nobody in the bot can see whether you joined.\n\n${url}\n\nNow tap 🔍 Find Partner and say hi 👋`,
    { reply_markup: { inline_keyboard: [[{ text: "📢 Join Community", url }]] } }
  );
}

// ---------------------------------------------------------------- Invites (5 dost = Ambassador tag)

const INVITE_TARGET = 5;
const INVITES_PER_DAY = 10;
let botUsernameCache = null;

async function getBotUsername(env) {
  if (botUsernameCache) return botUsernameCache;
  const r = await tg(env, "getMe", {});
  if (r.ok && r.result && r.result.username) botUsernameCache = r.result.username;
  return botUsernameCache;
}

async function ensureInviteCode(env, userId) {
  const u = await env.DB.prepare("SELECT invite_code FROM users WHERE user_id = ?").bind(userId).first();
  if (u && u.invite_code) return u.invite_code;
  for (let i = 0; i < 5; i++) {
    const code = Math.random().toString(36).slice(2, 10);
    if (code.length < 6) continue;
    const taken = await env.DB.prepare("SELECT 1 AS x FROM users WHERE invite_code = ?").bind(code).first();
    if (taken) continue;
    await env.DB.prepare("UPDATE users SET invite_code = ? WHERE user_id = ?").bind(code, userId).run();
    return code;
  }
  return null;
}

async function showInvite(env, userId, chatId) {
  const p = await getProfile(env, userId);
  if (!isComplete(p)) return send(env, chatId, "Please complete your profile first by typing /start");
  const code = await ensureInviteCode(env, userId);
  const uname = await getBotUsername(env);
  const counted = await count(env, "SELECT COUNT(*) FROM referrals WHERE inviter_id = ? AND status = 'counted'", userId);
  const waiting = await count(env, "SELECT COUNT(*) FROM referrals WHERE inviter_id = ? AND status = 'pending'", userId);
  const link = uname && code ? `https://t.me/${uname}?start=r_${code}` : null;
  const lines = [
    "🤝 Invite friends to Nexus",
    "",
    link ? `Your link:\n${link}` : `Your invite code: r_${code}`,
    "",
    p.ambassador ? "You are a 🤝 Ambassador. Thank you for growing Nexus!" : `Progress: ${counted}/${INVITE_TARGET} friends\nInvite ${INVITE_TARGET} friends to earn the 🤝 Ambassador tag.`,
  ];
  if (waiting > 0) lines.push(`Joined but not counted yet: ${waiting}`);
  lines.push("", "A friend counts after they finish their profile and chat at least twice. You only see numbers, never who joined.");
  const text = encodeURIComponent("Chat anonymously with people around the world on Nexus!");
  const kb = link ? { inline_keyboard: [[{ text: "📤 Share link", url: `https://t.me/share/url?url=${encodeURIComponent(link)}&text=${text}` }]] } : MAIN_KEYBOARD;
  return send(env, chatId, lines.join("\n"), { reply_markup: kb });
}

// /start r_CODE: sirf naye user ke liye, khud ko invite nahi, din me max INVITES_PER_DAY
async function recordReferral(env, inviteeId, code) {
  const inv = await env.DB.prepare("SELECT user_id FROM users WHERE invite_code = ?").bind(code).first();
  if (!inv || inv.user_id === inviteeId) return;
  const today = await count(env, "SELECT COUNT(*) FROM referrals WHERE inviter_id = ? AND ts > ?", inv.user_id, nowSec() - 86400);
  if (today >= INVITES_PER_DAY) return;
  await env.DB.prepare("INSERT OR IGNORE INTO referrals (invitee_id, inviter_id, ts, status) VALUES (?, ?, ?, 'pending')").bind(inviteeId, inv.user_id, nowSec()).run();
}

// Dost ne profile poori ki aur 2 chats kar li to inviter ki ginti me +1
async function creditReferrals(env, a, b) {
  const { results } = await env.DB.prepare(
    "SELECT r.invitee_id, r.inviter_id FROM referrals r JOIN users u ON u.user_id = r.invitee_id WHERE r.status = 'pending' AND r.invitee_id IN (?, ?) AND COALESCE(u.chat_count, 0) >= 2"
  ).bind(a, b).all();
  for (const r of results) {
    await env.DB.prepare("UPDATE referrals SET status = 'counted' WHERE invitee_id = ?").bind(r.invitee_id).run();
    const counted = await count(env, "SELECT COUNT(*) FROM referrals WHERE inviter_id = ? AND status = 'counted'", r.inviter_id);
    if (counted >= INVITE_TARGET) {
      const got = await env.DB.prepare("UPDATE users SET ambassador = 1 WHERE user_id = ? AND COALESCE(ambassador, 0) = 0 RETURNING user_id").bind(r.inviter_id).first();
      if (got) await notify(env, r.inviter_id, "🤝 Congratulations! You earned the Ambassador tag for inviting 5 friends. It now shows next to your badge.");
    } else {
      await notify(env, r.inviter_id, `🎉 A friend you invited joined Nexus and started chatting! Progress: ${counted}/${INVITE_TARGET}`);
    }
  }
}

// ---------------------------------------------------------------- Feedback

const FB_KINDS = { bug: "Bug", idea: "Idea", complaint: "Complaint", other: "Other" };
const FB_PER_DAY = 3;

async function startFeedback(env, userId, chatId) {
  const n = await count(env, "SELECT COUNT(*) FROM feedback WHERE user_id = ? AND ts > ?", userId, nowSec() - 86400);
  if (n >= FB_PER_DAY) return send(env, chatId, "You have sent enough feedback for today. Please try again tomorrow. Thank you!", { reply_markup: MAIN_KEYBOARD });
  return send(env, chatId, "💬 What kind of feedback would you like to share?", {
    reply_markup: { inline_keyboard: [
      [{ text: "🐞 Bug", callback_data: "fbk_bug" }, { text: "💡 Idea", callback_data: "fbk_idea" }],
      [{ text: "😕 Complaint", callback_data: "fbk_complaint" }, { text: "📝 Other", callback_data: "fbk_other" }],
    ] },
  });
}

async function handleFeedbackText(env, msg, st) {
  const chatId = msg.chat.id;
  const userId = msg.from.id;
  const text = (msg.text || "").trim();
  if (text.length < 10) return send(env, chatId, `Please write a little more (at least 10 characters, you wrote ${text.length}). Send /cancel to stop.`);
  if (hasLink(msg)) return send(env, chatId, "Links are not allowed in feedback. Please describe it in words.");
  const n = await count(env, "SELECT COUNT(*) FROM feedback WHERE user_id = ? AND ts > ?", userId, nowSec() - 86400);
  if (n >= FB_PER_DAY) {
    await clearState(env, userId);
    return send(env, chatId, "You have sent enough feedback for today. Please try again tomorrow.", { reply_markup: MAIN_KEYBOARD });
  }
  const kind = FB_KINDS[st.data] || "Other";
  const r = await env.DB.prepare("INSERT INTO feedback (user_id, kind, text, ts, status) VALUES (?, ?, ?, ?, 'new') RETURNING id").bind(userId, kind, text.slice(0, 1000), nowSec()).first();
  await clearState(env, userId);
  for (const a of adminsWith(env, "feedback")) {
    await send(env, a, `<b>💬 Feedback #${r.id}</b> (${kind})\nFrom: <code>${userId}</code>\n\n${esc(text.slice(0, 1000))}`, {
      parse_mode: "HTML",
      reply_markup: { inline_keyboard: [[{ text: "Reply", callback_data: `adm_fr_${r.id}` }]] },
    });
  }
  return send(env, chatId, "✅ Thank you! Your feedback was sent to the Nexus team.", { reply_markup: MAIN_KEYBOARD });
}

async function handleFeedbackReply(env, msg, st) {
  const adminId = msg.from.id;
  const id = Number(st.data);
  const fb = await env.DB.prepare("SELECT user_id FROM feedback WHERE id = ?").bind(id).first();
  await clearState(env, adminId);
  if (!fb) return send(env, msg.chat.id, "Feedback not found.");
  const text = (msg.text || "").trim().slice(0, 1500);
  await notify(env, fb.user_id, `📩 Reply from the Nexus team:\n\n${text}`); // chat me ho to chat ke baad milega
  await env.DB.prepare("UPDATE feedback SET status = 'replied' WHERE id = ?").bind(id).run();
  return send(env, msg.chat.id, `✅ Reply sent for feedback #${id}.`);
}

// ---------------------------------------------------------------- Official warning (opening + closing fixed, beech ka message admin likhta hai)

const WARN_OPEN = "⚠️ Official Notice from the Nexus Team\n\nDear user,\n\nThis is an official notice regarding your account on Nexus Anonymous Chat.\n\n";
const WARN_CLOSE = "\n\nPlease follow the community rules so that Nexus stays safe and respectful for everyone. Repeated violations may lead to a temporary or permanent ban.\n\nIf you believe this notice was sent by mistake, you can write to us using /feedback.\n\nRegards,\nNexus Team";
const buildWarning = (middle) => WARN_OPEN + middle + WARN_CLOSE;

// text na ho to admin se beech ka message maangta hai, ho to seedha preview dikhata hai
async function startWarn(env, adminId, chatId, uid, middle) {
  if (!(await getProfile(env, uid))) return send(env, chatId, "User not found.");
  if (isAdmin(env, uid)) return send(env, chatId, "You cannot warn an admin.");
  if (!middle) {
    await setState(env, adminId, "warn", String(uid));
    return send(env, chatId, `Write the middle part of the warning for user ${uid} (one message, 10-800 characters).\nThe opening and closing lines are added automatically. /cancel to stop.`);
  }
  middle = middle.trim();
  if (middle.length < 10 || middle.length > 800) return send(env, chatId, `The message must be 10-800 characters (yours: ${middle.length}). Try again.`);
  await setState(env, adminId, "warnp", JSON.stringify({ uid, middle }));
  return send(env, chatId, `<b>Preview for user <code>${uid}</code></b>\n\n${esc(buildWarning(middle))}`, {
    parse_mode: "HTML",
    reply_markup: { inline_keyboard: [[{ text: "✅ Send", callback_data: "adm_wsend" }, { text: "Cancel", callback_data: "adm_wcancel" }]] },
  });
}

// ---------------------------------------------------------------- Sources (log kahan se aa rahe hain)

// Admin ke liye: user kahan se aaya. Dost ke invite se aaya ho to kis dost ke link se, aur wo dost khud kahan se aaya tha.
async function describeSource(env, id) {
  const r = await env.DB.prepare("SELECT source FROM user_sources WHERE user_id = ?").bind(id).first();
  if (!r) return "unknown (joined before tracking)";
  if (r.source !== "invite") return r.source;
  const ref = await env.DB.prepare("SELECT inviter_id FROM referrals WHERE invitee_id = ?").bind(id).first();
  if (!ref) return "invite (inviter not recorded)";
  const up = await env.DB.prepare("SELECT source FROM user_sources WHERE user_id = ?").bind(ref.inviter_id).first();
  return `invite, invited by ${ref.inviter_id}` + (up ? ` (who came from ${up.source})` : "");
}

async function viewSources(env, days) {
  const since = days > 0 ? nowSec() - days * 86400 : 0;
  const { results } = await env.DB.prepare(
    `SELECT s.source AS source, COUNT(*) AS joined,
       SUM(CASE WHEN u.gender IS NOT NULL AND u.age IS NOT NULL AND u.language IS NOT NULL THEN 1 ELSE 0 END) AS profiled,
       SUM(CASE WHEN COALESCE(u.chat_count, 0) >= 1 THEN 1 ELSE 0 END) AS chatted,
       SUM(CASE WHEN u.last_seen IS NOT NULL AND u.created_at IS NOT NULL AND u.last_seen - u.created_at >= 86400 THEN 1 ELSE 0 END) AS came_back
     FROM user_sources s LEFT JOIN users u ON u.user_id = s.user_id
     WHERE s.ts > ?1 GROUP BY s.source ORDER BY joined DESC, source LIMIT 15`
  ).bind(since).all();
  const tracked = await count(env, "SELECT COUNT(*) FROM user_sources WHERE ts > ?", since);
  const before = await count(env, "SELECT COUNT(*) FROM users WHERE user_id NOT IN (SELECT user_id FROM user_sources)");
  const lines = results.map((r) => `<code>${esc(r.source)}</code>: ${r.joined} joined, ${r.profiled || 0} finished profile, ${r.chatted || 0} chatted, ${r.came_back || 0} came back`);
  const text = [
    `<b>Sources</b> (${days > 0 ? "last " + days + " days" : "all time"})`,
    `Tracked users: ${tracked}   Joined before tracking: ${before}`,
    "",
    ...(lines.length ? lines : ["No data yet. Share links made with /link name."]),
    "",
    "joined = pressed Start, finished profile = chose gender, age and language, chatted = had at least one chat, came back = used the bot again a day or more later.",
  ].join("\n");
  const srcRows = results.slice(0, 6).map((r) => [{ text: `${r.source} (${r.joined})`.slice(0, 40), callback_data: `adm_up_0_${r.source}`.slice(0, 64) }]);
  if (before > 0) srcRows.push([{ text: `before tracking (${before})`, callback_data: "adm_up_0_old" }]);
  return { text, kb: adminKb([[{ text: "Last 7 days", callback_data: "adm_src7" }, { text: "All time", callback_data: "adm_src" }], ...srcRows, [{ text: "All users list", callback_data: "adm_up_0_" }], backRow]) };
}

async function viewFeedback(env) {
  const total = await count(env, "SELECT COUNT(*) FROM feedback");
  const fresh = await count(env, "SELECT COUNT(*) FROM feedback WHERE status = 'new'");
  const { results } = await env.DB.prepare("SELECT id, kind, user_id, text, status FROM feedback ORDER BY id DESC LIMIT 8").all();
  const lines = [];
  for (const r of results) {
    lines.push(`#${r.id} [${esc(r.kind)}] ${r.status === "new" ? "NEW" : esc(r.status)} - <code>${r.user_id}</code>`);
    lines.push(esc((r.text || "").slice(0, 90)));
    lines.push("");
  }
  const kb = results.slice(0, 6).map((r) => [{ text: `Reply to #${r.id}`, callback_data: `adm_fr_${r.id}` }]);
  return {
    text: ["<b>Feedback</b>", `Total: ${total}   New: ${fresh}`, "", ...(lines.length ? lines : ["No feedback yet."])].join("\n"),
    kb: adminKb([...kb, backRow]),
  };
}

// ---------------------------------------------------------------- Admin panel

const adminKb = (rows) => ({ inline_keyboard: rows });
const backRow = [{ text: "Back", callback_data: "adm_home" }];

async function viewHome(env, viewerId) {
  const total = await count(env, "SELECT COUNT(*) FROM users");
  const chats = await count(env, "SELECT COUNT(*) FROM chats");
  const queue = await count(env, "SELECT COUNT(*) FROM queue");
  const banned = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 1");
  const gone = await count(env, "SELECT COUNT(*) FROM users WHERE inactive = 1");
  const s = await getSettings(env);
  const text = [
    "<b>Admin Panel</b>",
    "Nexus Anonymous Chat",
    "",
    `Users: <b>${total}</b>`,
    `Active chats: <b>${Math.floor(chats / 2)}</b>`,
    `Waiting in queue: <b>${queue}</b>`,
    `Banned: <b>${banned}</b>`,
    `Blocked / deleted: <b>${gone}</b> (reachable: <b>${total - gone}</b>)`,
    s.maintenance === "1" ? "\n<b>Maintenance mode is ON</b>" : "",
  ].join("\n");
  return {
    text,
    kb: adminKb(
      [
        [{ text: "Dashboard", callback_data: "adm_dash" }, { text: "Users", callback_data: "adm_users" }],
        [{ text: "Reports", callback_data: "adm_reports" }, { text: "Broadcast", callback_data: "adm_bc" }],
        [{ text: "Feedback", callback_data: "adm_fb" }, { text: "Settings", callback_data: "adm_set" }],
        [{ text: "Sources", callback_data: "adm_src" }, { text: "Admins", callback_data: "adm_pl" }],
        [{ text: "Refresh", callback_data: "adm_home" }, { text: "Close", callback_data: "adm_close" }],
      ]
        .map((row) => row.filter((b) => viewerId === undefined || admAllowed(env, viewerId, b.callback_data)))
        .filter((row) => row.length)
    ),
  };
}

async function distribution(env, col, total) {
  const { results } = await env.DB.prepare(`SELECT ${col} AS k, COUNT(*) AS c FROM users WHERE ${col} IS NOT NULL GROUP BY ${col} ORDER BY c DESC`).all();
  if (!results.length) return "  no data yet";
  return results.map((r) => `  ${esc(r.k)}: ${r.c} (${pct(r.c, total)})`).join("\n");
}

async function viewDashboard(env) {
  const t = nowSec();
  const today = startOfToday(t);
  const total = await count(env, "SELECT COUNT(*) FROM users");
  const newToday = await count(env, "SELECT COUNT(*) FROM users WHERE created_at >= ?", today);
  const new7 = await count(env, "SELECT COUNT(*) FROM users WHERE created_at >= ?", t - 7 * 86400);
  const act24 = await count(env, "SELECT COUNT(*) FROM users WHERE last_seen >= ?", t - 86400);
  const act7 = await count(env, "SELECT COUNT(*) FROM users WHERE last_seen >= ?", t - 7 * 86400);
  const banned = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 1");
  const gone = await count(env, "SELECT COUNT(*) FROM users WHERE inactive = 1");
  const chats = await count(env, "SELECT COUNT(*) FROM chats");
  const queue = await count(env, "SELECT COUNT(*) FROM queue");
  const chatsToday = await count(env, "SELECT chats FROM daily_stats WHERE day = ?", dayKey(t));
  const chatsAll = await count(env, "SELECT SUM(chats) FROM daily_stats");
  const repToday = await count(env, "SELECT COUNT(*) FROM reports WHERE ts >= ?", today);
  const text = [
    "<b>Dashboard</b>",
    `<i>${fmt(t)}</i>`,
    "",
    "<b>Users</b>",
    `  Total: ${total}`,
    `  New today: ${newToday}`,
    `  New (7 days): ${new7}`,
    `  Active (24h): ${act24}`,
    `  Active (7 days): ${act7}`,
    `  Banned: ${banned}`,
    `  Blocked / deleted: ${gone}  (reachable: ${total - gone})`,
    "",
    "<b>Live</b>",
    `  Active chats: ${Math.floor(chats / 2)}`,
    `  Waiting in queue: ${queue}`,
    "",
    "<b>Activity</b>",
    `  Chats started today: ${chatsToday}`,
    `  Chats started (all time): ${chatsAll}`,
    `  Reports today: ${repToday}`,
    "",
    "<b>Gender</b>",
    await distribution(env, "gender", total),
    "",
    "<b>Age group</b>",
    await distribution(env, "age", total),
    "",
    "<b>Language</b>",
    await distribution(env, "language", total),
  ].join("\n");
  return { text, kb: adminKb([[{ text: "Refresh", callback_data: "adm_dash" }, ...backRow]]) };
}

const agoText = (ts) => {
  if (!ts) return "?";
  const d = nowSec() - ts;
  if (d < 3600) return Math.max(1, Math.floor(d / 60)) + "m ago";
  if (d < 86400) return Math.floor(d / 3600) + "h ago";
  return Math.floor(d / 86400) + "d ago";
};

// Kaun kahan se aaya: 10 users ek page par. source = naam (jaise botlist), "old" = tracking se pehle wale, null = sab
async function viewUsers(env, page = 0, source = null) {
  const per = 10;
  const filt = source === "old" ? "s.source IS NULL" : source ? "s.source = ?" : "1 = 1";
  const args = source && source !== "old" ? [source] : [];
  const base = `FROM users u LEFT JOIN user_sources s ON s.user_id = u.user_id WHERE ${filt}`;
  const total = await count(env, `SELECT COUNT(*) ${base}`, ...args);
  const banned = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 1");
  const pages = Math.max(1, Math.ceil(total / per));
  page = Math.min(Math.max(0, Math.floor(page) || 0), pages - 1);
  const { results } = await env.DB.prepare(
    `SELECT u.user_id, u.username, u.gender, u.age, u.language, u.created_at, COALESCE(u.chat_count, 0) AS chats, s.source AS source ${base} ORDER BY u.created_at DESC, u.user_id DESC LIMIT ${per} OFFSET ${page * per}`
  ).bind(...args).all();
  const lines = results.map((r, n) =>
    `${page * per + n + 1}. <code>${r.user_id}</code>${r.username ? " @" + esc(r.username) : ""}\n    ${esc((r.gender || "-").slice(0, 1))} ${esc(r.age || "-")} · ${esc(r.language || "-")} · <b>${esc(r.source || "before tracking")}</b> · ${r.chats} chats · ${agoText(r.created_at)}`
  );
  const label = source === "old" ? "before tracking" : source ? source : "all sources";
  const text = [
    "<b>Users: who came from where</b>",
    `Showing: ${esc(label)}   Page ${page + 1}/${pages}   Total: ${total}   Banned: ${banned}`,
    "",
    lines.length ? lines.join("\n") : "  no users here",
    "",
    "Tap an ID to copy it, then /user ID for the full card.",
    "Filters: /users botlist   /users old   /users 2",
  ].join("\n");
  const src = source || "";
  const nav = [];
  if (page > 0) nav.push({ text: "⬅ Prev", callback_data: `adm_up_${page - 1}_${src}` });
  if (page < pages - 1) nav.push({ text: "Next ➡", callback_data: `adm_up_${page + 1}_${src}` });
  const rows = [];
  if (nav.length) rows.push(nav);
  if (source) rows.push([{ text: "All users", callback_data: "adm_up_0_" }]);
  rows.push([{ text: "Sources summary", callback_data: "adm_src" }, { text: "Banned users", callback_data: "adm_banned" }]);
  rows.push(backRow);
  return { text, kb: adminKb(rows) };
}

async function viewBanned(env) {
  const { results } = await env.DB.prepare("SELECT user_id, ban_reason FROM users WHERE banned = 1 ORDER BY user_id DESC LIMIT 10").all();
  const text = ["<b>Banned users</b>", "", results.length ? results.map((r) => `  <code>${r.user_id}</code>  ${esc(r.ban_reason || "")}`).join("\n") : "  nobody is banned"].join("\n");
  const rows = results.map((r) => [{ text: `View ${r.user_id}`, callback_data: `adm_u_${r.user_id}` }]);
  rows.push([{ text: "Back", callback_data: "adm_users" }]);
  return { text, kb: adminKb(rows) };
}

async function viewUserCard(env, id) {
  const u = await env.DB.prepare("SELECT user_id, username, gender, age, language, created_at, last_seen, banned, ban_reason, ban_until, ban_count FROM users WHERE user_id = ?").bind(id).first();
  if (!u) return { text: `User <code>${id}</code> not found.`, kb: adminKb([[{ text: "Back", callback_data: "adm_users" }]]) };
  const partner = await getPartner(env, id);
  const queued = await inQueue(env, id);
  const reps = await env.DB.prepare("SELECT COUNT(*) AS c, COUNT(DISTINCT reporter_id) AS d FROM reports WHERE reported_id = ?").bind(id).first();
  const saved = await count(env, "SELECT COUNT(*) FROM saved_partners WHERE user_id = ?", id);
  let status = "Idle";
  if (u.banned) status = `Banned${u.ban_reason ? " (" + esc(u.ban_reason) + ")" : ""}${u.ban_until ? " until " + fmt(u.ban_until) : ", permanent"}`;
  else if (partner) status = "In a chat";
  else if (queued) status = "Searching";
  const text = [
    `<b>User ${id}</b>`,
    `Username: ${u.username ? "@" + esc(u.username) : "none"}`,
    `Gender: ${esc(u.gender || "-")}`,
    `Age group: ${esc(u.age || "-")}`,
    `Language: ${esc(u.language || "-")}`,
    `Joined: ${fmt(u.created_at)}`,
    `Last seen: ${fmt(u.last_seen)}`,
    `Status: ${status}`,
    `Reports against: ${reps.c} (from ${reps.d} users)`,
    `Saved partners: ${saved}`,
    `Bans so far: ${u.ban_count || 0}`,
    `Warnings sent: ${await count(env, "SELECT COUNT(*) FROM warnings WHERE user_id = ?", id)}`,
    `Came from: ${esc(await describeSource(env, id))}`,
  ].join("\n");
  const action = u.banned ? { text: "Unban user", callback_data: `adm_unban_${id}` } : { text: "Ban user", callback_data: `adm_ban_${id}` };
  return { text, kb: adminKb([[action, { text: "⚠️ Warn", callback_data: `adm_warn_${id}` }], [{ text: "Refresh", callback_data: `adm_u_${id}` }, { text: "Back", callback_data: "adm_users" }]]) };
}

async function viewReports(env) {
  const t = nowSec();
  const total = await count(env, "SELECT COUNT(*) FROM reports");
  const last24 = await count(env, "SELECT COUNT(*) FROM reports WHERE ts > ?", t - 86400);
  const byReason = (await env.DB.prepare("SELECT reason, COUNT(*) AS c FROM reports GROUP BY reason ORDER BY c DESC").all()).results;
  const top = (await env.DB.prepare("SELECT reported_id, COUNT(DISTINCT reporter_id) AS d FROM reports WHERE ts > ? GROUP BY reported_id ORDER BY d DESC LIMIT 5").bind(t - 7 * 86400).all()).results;
  const latest = (await env.DB.prepare("SELECT reporter_id, reported_id, reason, ts FROM reports ORDER BY id DESC LIMIT 8").all()).results;
  const text = [
    "<b>Reports</b>",
    `Total: ${total}   Last 24h: ${last24}`,
    "",
    "<b>By reason</b>",
    byReason.length ? byReason.map((r) => `  ${esc(r.reason)}: ${r.c}`).join("\n") : "  no reports yet",
    "",
    "<b>Most reported (7 days)</b>",
    top.length ? top.map((r) => `  <code>${r.reported_id}</code>: ${r.d} reporters`).join("\n") : "  none",
    "",
    "<b>Latest</b>",
    latest.length ? latest.map((r) => `  ${fmt(r.ts)}  <code>${r.reporter_id}</code> reported <code>${r.reported_id}</code>: ${esc(r.reason)}`).join("\n") : "  none",
  ].join("\n");
  const rows = top.slice(0, 3).map((r) => [{ text: `View ${r.reported_id}`, callback_data: `adm_u_${r.reported_id}` }]);
  rows.push([{ text: "Refresh", callback_data: "adm_reports" }, ...backRow]);
  return { text, kb: adminKb(rows) };
}

async function viewBroadcast(env) {
  const last = await env.DB.prepare("SELECT * FROM broadcasts WHERE status != 'draft' ORDER BY id DESC LIMIT 1").first();
  const chunk = cfg(env, "BROADCAST_CHUNK");
  const lines = [
    "<b>Broadcast</b>",
    "",
    "Send a message to all users:",
    "  /broadcast &lt;your message&gt;",
    "",
    "Or send any message (text, photo, video, sticker) and reply to it with /broadcast to forward that exact content to everyone.",
    "",
    "You will get a preview with a confirm button before anything is sent.",
    `Delivery speed: ${chunk} users per minute (change with BROADCAST_CHUNK).`,
  ];
  const rows = [];
  if (last) {
    lines.push("", `<b>Last broadcast #${last.id}</b>`, `Status: ${esc(last.status)}`, `Sent: ${last.sent} / ${last.total}   Failed: ${last.failed}`, `Started: ${fmt(last.created_at)}`);
    if (last.status === "running") rows.push([{ text: "Stop broadcast", callback_data: `adm_bcstop_${last.id}` }]);
  }
  rows.push([{ text: "Refresh", callback_data: "adm_bc" }, ...backRow]);
  return { text: lines.join("\n"), kb: adminKb(rows) };
}

async function viewSettings(env) {
  const s = await getSettings(env);
  const maint = s.maintenance === "1";
  const mediaOff = s.media_off === "1";
  const comm = s.community_required === "1";
  const verified = await count(env, "SELECT COUNT(*) FROM community_ok");
  const totalUsers = await count(env, "SELECT COUNT(*) FROM users");
  const leftCount = await count(env, "SELECT COUNT(*) FROM community_left");
  const text = [
    "<b>Settings</b>",
    "",
    `Maintenance mode: <b>${maint ? "ON" : "OFF"}</b>`,
    "  When ON, only admins can use the bot.",
    `Media sharing: <b>${mediaOff ? "DISABLED" : "ENABLED"}</b>`,
    "  When disabled, only text can be sent in chats.",
    `Community required: <b>${comm ? "ON" : "OFF"}</b>`,
    "  When ON, every user must join the community channel once. Verified: " + verified + " of " + totalUsers + " users. Left the channel: " + leftCount + ".",
    `Blocked / deleted users found: <b>${await count(env, "SELECT COUNT(*) FROM users WHERE inactive = 1")}</b>`,
    "  The bot finds them when a message to them fails. Tap 'Find blocked users' to check everyone now.",
    `Ads: <b>${s.ads_on === "1" ? "ON" : "OFF"}</b>${env.ADSGRAM_TOKEN ? "" : " (ADSGRAM_TOKEN secret missing)"}`,
    `  Ads per user per day: <b>${adsPerDay(s)}</b> (at least 2 hours apart, max ${AD_PER_DAY_MAX}). Shown only after a chat ends.`,
    `Reminders: <b>${s.remind_on === "1" ? "ON" : "OFF"}</b>`,
    "  When ON, users who stop using the bot get a reminder after 3, 7 and 14 days, then every 7 days (9 AM to 9 PM IST, max " + REMIND_MAX + "). Resets when they come back.",
    "",
    `Match gap: ${cfg(env, "GAP_MIN_SECONDS")} to ${cfg(env, "GAP_MAX_SECONDS")} seconds`,
    `Warning after: ${cfg(env, "WARN_AFTER_REPORTS")} different reporters`,
    `Auto-ban after: ${cfg(env, "AUTO_BAN_REPORTS")} different reporters`,
    "Ban ladder: 30 days, then 1 year, then permanent.",
    "",
    "Gap and auto-ban values are changed from Worker variables.",
  ].join("\n");
  return {
    text,
    kb: adminKb([
      [{ text: maint ? "Turn maintenance OFF" : "Turn maintenance ON", callback_data: "adm_tog_maint" }],
      [{ text: mediaOff ? "Enable media sharing" : "Disable media sharing", callback_data: "adm_tog_media" }],
      [{ text: comm ? "Turn community required OFF" : "Turn community required ON", callback_data: "adm_tog_comm" }],
      [{ text: s.ads_on === "1" ? "Turn ads OFF" : "Turn ads ON", callback_data: "adm_tog_ads" }],
      [
        { text: "➖", callback_data: "adm_tog_adsdn" },
        { text: `Ads per day: ${adsPerDay(s)}`, callback_data: "adm_tog_adsno" },
        { text: "➕", callback_data: "adm_tog_adsup" },
      ],
      [{ text: s.remind_on === "1" ? "Turn reminders OFF" : "Turn reminders ON", callback_data: "adm_tog_remind" }],
      [{ text: "🔍 Check community members", callback_data: "adm_sweep" }],
      [{ text: "🚫 Find blocked users", callback_data: "adm_scanb" }],
      [{ text: "🧹 Clear stuck chats", callback_data: "adm_clrchats" }],
      backRow,
    ]),
  };
}

async function sendView(env, chatId, view) {
  return send(env, chatId, view.text, { parse_mode: "HTML", reply_markup: view.kb });
}
async function editView(env, chatId, mid, view) {
  return editText(env, chatId, mid, view.text, { parse_mode: "HTML", reply_markup: view.kb });
}

// ---------------------------------------------------------------- Broadcast

async function createBroadcastDraft(env, msg, arg) {
  const reply = msg.reply_to_message;
  if (!reply && !arg) return null;
  const mode = reply ? "copy" : "text";
  const r = await env.DB.prepare(
    "INSERT INTO broadcasts (admin_id, mode, text, from_chat_id, from_message_id, status, created_at) VALUES (?, ?, ?, ?, ?, 'draft', ?) RETURNING id"
  ).bind(msg.from.id, mode, reply ? null : arg, reply ? msg.chat.id : null, reply ? reply.message_id : null, nowSec()).first();
  return { id: r.id, mode };
}

// /pinall: kisi message pe reply karke bhejo, bina preview ke sabko bhejta aur pin karta hai
async function onPinAllCommand(env, msg) {
  const chatId = msg.chat.id;
  const reply = msg.reply_to_message;
  if (!reply) return send(env, chatId, "Usage: jis message ko sabke chat me pin karna hai, us par reply karke /pinall bhejo.");
  const total = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 0 AND COALESCE(inactive, 0) = 0");
  const r = await env.DB.prepare(
    "INSERT INTO broadcasts (admin_id, mode, text, from_chat_id, from_message_id, status, total, cursor, created_at) VALUES (?, 'pin', NULL, ?, ?, 'running', ?, 0, ?) RETURNING id"
  ).bind(msg.from.id, chatId, reply.message_id, total, nowSec()).first();
  const perMin = Math.max(1, Math.floor(cfg(env, "BROADCAST_CHUNK") / 2));
  await send(env, chatId, `Pin broadcast #${r.id} started. Sending and pinning for ${total} users.\nSpeed: ${perMin} users per minute (about ${Math.max(1, Math.ceil(total / perMin))} min).\nFinal report yahin aayega.`);
  await processBroadcast(env); // pehla chunk abhi, baaki cron se
}

// /unpinall: sabke chat se pinned message hata deta hai
async function onUnpinAllCommand(env, msg) {
  const chatId = msg.chat.id;
  const total = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 0 AND COALESCE(inactive, 0) = 0");
  const r = await env.DB.prepare(
    "INSERT INTO broadcasts (admin_id, mode, text, from_chat_id, from_message_id, status, total, cursor, created_at) VALUES (?, 'unpin', NULL, NULL, NULL, 'running', ?, 0, ?) RETURNING id"
  ).bind(msg.from.id, total, nowSec()).first();
  await send(env, chatId, `Unpin broadcast #${r.id} started. Removing pinned message for ${total} users.\nFinal report yahin aayega.`);
  await processBroadcast(env);
}

async function onBroadcastCommand(env, msg, arg) {
  const chatId = msg.chat.id;
  const draft = await createBroadcastDraft(env, msg, arg);
  if (!draft) {
    return sendView(env, chatId, await viewBroadcast(env));
  }
  const total = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 0 AND COALESCE(inactive, 0) = 0");
  const head = `<b>Broadcast preview</b>\nThis will be sent to <b>${total}</b> users.`;
  if (draft.mode === "text") {
    await send(env, chatId, `${head}\n\n${esc(arg)}`, { parse_mode: "HTML" });
  } else {
    await send(env, chatId, `${head}\nThe message you replied to will be copied to every user.`, { parse_mode: "HTML" });
  }
  return send(env, chatId, "Send this broadcast now?", {
    reply_markup: { inline_keyboard: [[{ text: "Send now", callback_data: `bc_go_${draft.id}` }, { text: "Cancel", callback_data: `bc_cancel_${draft.id}` }]] },
  });
}

async function deliverBroadcast(env, job, userId) {
  if (job.mode === "unpin") {
    // /unpinall: user ke chat me bot ke saare pinned messages hata do
    const u = await tg(env, "unpinAllChatMessages", { chat_id: userId });
    return !!u.ok;
  }
  const r =
    job.mode === "text"
      ? await tg(env, "sendMessage", { chat_id: userId, text: job.text })
      : await tg(env, "copyMessage", { chat_id: userId, from_chat_id: job.from_chat_id, message_id: job.from_message_id });
  if (r.ok && job.mode === "pin") {
    // /pinall: message user ke chat me pin karo (silent, bina notification ke)
    const mid = r.result && r.result.message_id;
    if (mid) await tg(env, "pinChatMessage", { chat_id: userId, message_id: mid, disable_notification: true });
  }
  return !!r.ok;
}

// Ek baar mein ek chunk bhejta hai. Cron har minute isse chalata hai.
async function processBroadcast(env) {
  const now = nowSec();
  const job = await env.DB.prepare(
    `UPDATE broadcasts SET lock_until = ?1 WHERE id = (
       SELECT id FROM broadcasts WHERE status = 'running' AND (lock_until IS NULL OR lock_until < ?2) ORDER BY id LIMIT 1
     ) RETURNING *`
  ).bind(now + 60, now).first();
  if (!job) return false;

  const baseChunk = cfg(env, "BROADCAST_CHUNK");
  const chunk = job.mode === "pin" ? Math.max(1, Math.floor(baseChunk / 2)) : baseChunk; // pin = 2 calls per user
  const { results: users } = await env.DB.prepare("SELECT user_id FROM users WHERE banned = 0 AND COALESCE(inactive, 0) = 0 AND user_id > ? ORDER BY user_id LIMIT ?").bind(job.cursor, chunk).all();

  let sent = 0;
  let failed = 0;
  for (let i = 0; i < users.length; i += 10) {
    await Promise.all(
      users.slice(i, i + 10).map(async (u) => {
        (await deliverBroadcast(env, job, u.user_id)) ? sent++ : failed++;
      })
    );
  }
  await flushInactive(env);
  const cursor = users.length ? users[users.length - 1].user_id : job.cursor;
  const done = users.length < chunk;
  await env.DB.prepare("UPDATE broadcasts SET sent = sent + ?, failed = failed + ?, cursor = ?, lock_until = NULL, status = ?, finished_at = ? WHERE id = ? AND status = 'running'")
    .bind(sent, failed, cursor, done ? "done" : "running", done ? nowSec() : null, job.id)
    .run();
  if (done) {
    const fin = await env.DB.prepare("SELECT sent, failed, total FROM broadcasts WHERE id = ?").bind(job.id).first();
    await send(env, job.admin_id, `<b>Broadcast #${job.id} finished</b>\nDelivered: ${fin.sent} / ${fin.total}\nFailed (blocked or deleted accounts): ${fin.failed}`, { parse_mode: "HTML" });
  }
  return true;
}

// ---------------------------------------------------------------- Gate (ban / maintenance)

// Banned user: sirf ban ka message aur appeal ka option dikhta hai
async function handleBanned(env, user, chatId, profile, input) {
  const min = cfg(env, "MIN_REPORT_TEXT");
  if (input.data === "appeal_start") {
    if (profile.appeal_state === 1) return send(env, chatId, "Your appeal is already with our team. Please wait for a reply.");
    if (profile.appeal_state === 2) return send(env, chatId, "Your appeal for this ban has already been reviewed.");
    await setState(env, user.id, "appeal", "");
    return send(env, chatId, `Please write your appeal in a few lines (at least ${min} characters). Tell us what happened.`);
  }
  const st = await getState(env, user.id);
  if (input.text && !input.text.startsWith("/") && st && st.kind === "appeal" && profile.appeal_state === 0) {
    const text = input.text.trim();
    if (text.length < min) {
      return send(env, chatId, `Please write a little more (at least ${min} characters, you wrote ${text.length}).`);
    }
    await env.DB.prepare("INSERT INTO appeals (user_id, text, ts, status) VALUES (?, ?, ?, 'open')").bind(user.id, text, nowSec()).run();
    await env.DB.prepare("UPDATE users SET appeal_state = 1 WHERE user_id = ?").bind(user.id).run();
    await clearState(env, user.id);
    for (const a of adminsWith(env, "reports")) {
      await send(env, a, [
        "<b>Ban appeal</b>",
        `User: <code>${user.id}</code>`,
        `Ban: ${profile.ban_until ? "until " + fmt(profile.ban_until) : "permanent"} (ban no. ${profile.ban_count || 1})`,
        `Reason: ${esc(profile.ban_reason || "-")}`,
        "",
        esc(text),
      ].join("\n"), {
        parse_mode: "HTML",
        reply_markup: { inline_keyboard: [[{ text: "Unban", callback_data: `adm_apok_${user.id}` }, { text: "Reject", callback_data: `adm_apno_${user.id}` }], [{ text: "View user", callback_data: `adm_u_${user.id}` }]] },
      });
    }
    return send(env, chatId, "Your appeal has been sent. We will review it.");
  }
  return send(env, chatId, banNotice(profile.ban_until), profile.appeal_state === 0 ? { reply_markup: APPEAL_KB } : {});
}


// ---------------------------------------------------------------- Community gate
// Ek baar channel join verify hota hai, uske baad kabhi dobara check nahi. Admin settings se ON/OFF.

const COMM_EXEMPT_CB = ["lk_", "dl_", "lv_", "rpt_", "rptb_"]; // chat ke baad rating / report buttons ko na roko
let commBrokenUntil = 0; // check kharab ho to thodi der users ko mat roko

const isSearchAction = (input) =>
  !!((input.text && (input.text === BTN_SEARCH || input.text === BTN_NEXT || /^\/(?:search|next)(?:@\w+)?(?:\s|$)/i.test(input.text))) ||
    (input.data && (input.data === "action_search" || input.data.startsWith("act_next_"))));

function communityChat(env) {
  if (env.COMMUNITY_CHAT) return env.COMMUNITY_CHAT;
  const m = (env.COMMUNITY_URL || COMMUNITY_URL_DEFAULT).match(/t\.me\/([A-Za-z0-9_]{4,})\/?$/);
  return m ? "@" + m[1] : null;
}

// { member: true/false } ya { error: "..." }
async function checkCommunity(env, uid) {
  const chat = communityChat(env);
  if (!chat) return { error: "Community channel username not found. Set COMMUNITY_CHAT (like @anonymuscht)." };
  const r = await tg(env, "getChatMember", { chat_id: chat, user_id: uid });
  if (!r.ok || !r.result) return { error: r.description || "unknown error" };
  const st = r.result.status;
  return { member: st === "creator" || st === "administrator" || st === "member" || (st === "restricted" && !!r.result.is_member) };
}

async function notifyCommunityProblem(env, why) {
  commBrokenUntil = Date.now() + 5 * 60 * 1000;
  const s = await getSettings(env);
  if (s.community_err_sent === "1") return;
  await setSetting(env, "community_err_sent", "1");
  for (const a of adminsWith(env, "settings")) {
    await send(env, a, `⚠️ Community check is not working, so users are NOT being blocked right now.\n\nReason: ${why}\n\nMake sure the bot is an admin of the channel (${communityChat(env) || "channel not set"}). This message comes only once until it works again.`);
  }
}

async function showCommunityGate(env, user, chatId, profile, input) {
  // /start link ke saath aaya (referral / source) to gate ki wajah se wo kho na jaye
  const m = input.text && input.text.match(/^\/start(?:@\w+)?\s+(\S+)/i);
  if (m && !isComplete(profile)) {
    const refm = m[1].match(/^r_([a-z0-9]{6,12})$/i);
    const srcm = m[1].match(/^src_([a-z0-9_-]{1,40})$/i);
    if (refm) await recordReferral(env, user.id, refm[1].toLowerCase());
    const source = srcm ? srcm[1].toLowerCase() : refm ? "invite" : "direct";
    await env.DB.prepare("INSERT OR IGNORE INTO user_sources (user_id, source, ts) VALUES (?, ?, ?)").bind(user.id, source, nowSec()).run();
  }
  const url = env.COMMUNITY_URL || COMMUNITY_URL_DEFAULT;
  const left = await count(env, "SELECT COUNT(*) FROM community_left WHERE user_id = ?", user.id);
  return send(
    env,
    chatId,
    (left
      ? "Looks like you left our community channel. Please join again to find new partners 💜"
      : "To use Nexus, please join our community channel 💜\nIt has all important updates, polls and news.") +
      "\n\nChats stay anonymous. Only the channel admin can see channel members.",
    { reply_markup: { inline_keyboard: [[{ text: "📢 Join Community", url }, { text: "✅ I've joined", callback_data: "comm_check" }]] } }
  );
}

// true = user aage badh sakta hai
async function communityGate(env, user, chatId, profile, input, s) {
  if (s.community_required !== "1" || isAdmin(env, user.id)) return true;
  if (input.data === "comm_check") return true;
  if (profile && profile.comm_ok) return true;
  const searching = isSearchAction(input);
  if (profile && profile.chat_partner && !searching) return true; // chalti chat beech me nahi katni (sirf Next/Search dabane par gate)
  if (profile && profile.in_queue) return true;
  if (input.st) return true; // kisi flow ke beech me (report, feedback) wahi flow chalne do
  if (input.data && COMM_EXEMPT_CB.some((x) => input.data.startsWith(x))) return true;
  if (Date.now() < commBrokenUntil) return true;
  if (!profile && (await count(env, "SELECT COUNT(*) FROM community_ok WHERE user_id = ?", user.id))) return true;
  // Chat chal rahi thi aur Next dabaya: chat khatam, naya partner nahi, uski jagah gate
  if (profile && profile.chat_partner) await stopChat(env, user.id, chatId, profile);
  // Poora gate /start, Find Partner aur Next par. Baaki jagah chhota sa ishara.
  if (searching || (input.text && /^\/start(?:@\w+)?(?:\s|$)/i.test(input.text))) await showCommunityGate(env, user, chatId, profile, input);
  else await send(env, chatId, "Please type /start to continue.");
  return false;
}

async function onCommunityCheck(env, user, chatId, mid, answer, edit) {
  const r = await checkCommunity(env, user.id);
  if (r.error) {
    await notifyCommunityProblem(env, r.error);
    await answer();
    await edit("✅ Thanks! You can continue now.");
    return onCommand(env, { chat: { id: chatId }, from: user, text: "/start" }, null);
  }
  if (!r.member) return answer("Please join the channel first, then tap ✅ I've joined again.", true);
  await env.DB.batch([
    env.DB.prepare("INSERT OR IGNORE INTO users (user_id, username, created_at) VALUES (?, ?, ?)").bind(user.id, user.username ?? null, nowSec()),
    env.DB.prepare("INSERT OR IGNORE INTO community_ok (user_id, ts) VALUES (?, ?)").bind(user.id, nowSec()),
    env.DB.prepare("DELETE FROM community_left WHERE user_id = ?").bind(user.id),
  ]);
  const st = await getSettings(env);
  if (st.community_err_sent === "1") await setSetting(env, "community_err_sent", "0"); // check phir kaam kar raha hai
  await answer();
  await edit("✅ Thanks for joining! You're all set.");
  return onCommand(env, { chat: { id: chatId }, from: user, text: "/start" }, null);
}


// ---------------------------------------------------------------- /post : users ki post channel ke liye (admin approve karta hai)

const POST_PER_DAY = 3; // bheji hui har post ginti hoti hai (approve ho ya reject)
const POST_MIN = 20;
const POST_MAX = 3500; // Telegram message 4096 tak hi leta hai (niche ka link bhi judta hai)
let botUserCache = null;

async function botUsername(env) {
  if (env.BOT_USERNAME) return String(env.BOT_USERNAME).replace(/^@/, "");
  if (!botUserCache) {
    const r = await tg(env, "getMe", {});
    if (r.ok && r.result && r.result.username) botUserCache = r.result.username;
  }
  return botUserCache;
}

const postsToday = (env, userId) => count(env, "SELECT COUNT(*) FROM posts WHERE user_id = ? AND ts >= ?", userId, startOfToday(nowSec()));

async function startPost(env, user, chatId, profile) {
  if (!isComplete(profile)) return send(env, chatId, "Please finish setting up your profile with /start first.");
  if (profile.chat_partner) return send(env, chatId, "You are in a chat right now. End it first, then use /post.", { reply_markup: MAIN_KEYBOARD });
  if (!adminsWith(env, "posts").length || !communityChat(env)) return send(env, chatId, "Posting is not available right now. Please try again later.", { reply_markup: MAIN_KEYBOARD });
  const used = await postsToday(env, user.id);
  if (used >= POST_PER_DAY) return send(env, chatId, `You have already sent ${POST_PER_DAY} posts today. Please try again tomorrow.`, { reply_markup: MAIN_KEYBOARD });
  await setState(env, user.id, "post");
  return send(env, chatId, `✍️ Send your post as a text message (at least ${POST_MIN} characters).\n\nThe team checks it first. If approved, it appears in our channel. Your name stays hidden.\n\nYou have ${POST_PER_DAY - used} post(s) left today. Send /cancel to stop.`);
}

const postCard = (p, footer) => `📝 Post #${p.id}\nFrom: ${p.user_id}\n\n${p.text}${footer ? "\n\n" + footer : ""}`;

async function handlePostText(env, msg) {
  const chatId = msg.chat.id;
  const userId = msg.from.id;
  if (!msg.text) return send(env, chatId, "Only text posts for now. Please send your post as text, or /cancel.");
  const text = msg.text.trim();
  if (text.length < POST_MIN) return send(env, chatId, `Please write a little more, at least ${POST_MIN} characters (you wrote ${text.length}). Send /cancel to stop.`);
  if (text.length > POST_MAX) return send(env, chatId, `That is too long for one post (${text.length} characters). Please keep it under ${POST_MAX}.`);
  const used = await postsToday(env, userId);
  if (used >= POST_PER_DAY) {
    await clearState(env, userId);
    return send(env, chatId, `You have already sent ${POST_PER_DAY} posts today. Please try again tomorrow.`, { reply_markup: MAIN_KEYBOARD });
  }
  const p = await env.DB.prepare("INSERT INTO posts (user_id, text, ts) VALUES (?, ?, ?) RETURNING id, user_id, text").bind(userId, text, nowSec()).first();
  await clearState(env, userId);
  for (const a of adminsWith(env, "posts")) {
    const r = await send(env, a, postCard(p), {
      reply_markup: { inline_keyboard: [[{ text: "✅ Approve", callback_data: `post_ok_${p.id}` }, { text: "❌ Reject", callback_data: `post_no_${p.id}` }]] },
    });
    if (r.ok && r.result) await env.DB.prepare("INSERT INTO post_msgs (post_id, admin_id, message_id) VALUES (?, ?, ?)").bind(p.id, a, r.result.message_id).run();
  }
  return send(env, chatId, `✅ Your post was sent for review. You have ${Math.max(0, POST_PER_DAY - used - 1)} post(s) left today.`, { reply_markup: MAIN_KEYBOARD });
}

async function onPostDecision(env, user, data, answer) {
  if (!can(env, user.id, "posts")) return answer("You do not have permission for posts.", true);
  const approve = data.startsWith("post_ok_");
  const id = Number(data.split("_")[2]);
  const p = await env.DB.prepare("SELECT id, user_id, text, status FROM posts WHERE id = ?").bind(id).first();
  if (!p) return answer("Post not found", true);
  const who = user.first_name || String(user.id);
  const refresh = async (footer) => {
    const rows = await env.DB.prepare("SELECT admin_id, message_id FROM post_msgs WHERE post_id = ?").bind(id).all();
    for (const m of rows.results || []) await editText(env, m.admin_id, m.message_id, postCard(p, footer)); // buttons hat jaate hain
  };
  if (p.status !== "pending") {
    await answer(`Already ${p.status}.`, true);
    return refresh(`${p.status === "approved" ? "✅ Approved" : "❌ Rejected"} by another admin`);
  }
  // pehle claim: do admin ek saath dabayein to post ek hi baar jaaye
  const claim = await env.DB.prepare("UPDATE posts SET status = ?, decided_by = ? WHERE id = ? AND status = 'pending'").bind(approve ? "approved" : "rejected", user.id, id).run();
  if (!claim.meta || !claim.meta.changes) return answer("Someone else just decided this.", true);

  if (approve) {
    const bot = await botUsername(env);
    const r = await tg(env, "sendMessage", {
      chat_id: communityChat(env),
      text: p.text + (bot ? `\n\n─────\n🤖 Apni post bhejo: @${bot}` : ""),
      link_preview_options: { is_disabled: true },
    });
    if (!r.ok) {
      await env.DB.prepare("UPDATE posts SET status = 'pending', decided_by = NULL WHERE id = ?").bind(id).run();
      return answer(`Could not post to the channel: ${r.description || "unknown error"}. Make sure the bot is a channel admin.`, true);
    }
  }
  await logAction(env, user.id, approve ? "post-approve" : "post-reject", p.user_id, `post #${id}`);
  await answer(approve ? "Posted ✅" : "Rejected");
  await refresh(`${approve ? "✅ Approved" : "❌ Rejected"} by ${who}`);
  await notify(env, p.user_id, approve ? "✅ Your post was approved and is now in our channel." : "❌ Your post was not approved this time.");
}


// Channel chhodne par verified hata do (Telegram chat_member update bhejta hai, bot channel admin ho to)
async function markLeft(env, uid) {
  await env.DB.batch([
    env.DB.prepare("INSERT OR REPLACE INTO community_left (user_id, ts) SELECT user_id, ? FROM community_ok WHERE user_id = ?").bind(nowSec(), uid),
    env.DB.prepare("DELETE FROM community_ok WHERE user_id = ?").bind(uid),
  ]);
}

async function onChatMember(env, cm) {
  const chat = communityChat(env);
  if (!chat || !cm || !cm.chat) return;
  const same = chat.startsWith("@") ? String(cm.chat.username || "").toLowerCase() === chat.slice(1).toLowerCase() : String(cm.chat.id) === chat;
  const n = cm.new_chat_member;
  if (!same || !n || !n.user) return;
  const gone = n.status === "left" || n.status === "kicked" || (n.status === "restricted" && !n.is_member);
  if (gone) await markLeft(env, n.user.id);
}

// Admin button: verified users ko 35-35 ke batch mein dobara check karo (Cloudflare free plan ki limit)
async function sweepMembers(env, adminId) {
  const SWEEP_BATCH = 35;
  const s = await getSettings(env);
  let last = Number(s.sweep_last || 0);
  if (!last) {
    await setSetting(env, "sweep_total", String(await count(env, "SELECT COUNT(*) FROM community_ok")));
    await setSetting(env, "sweep_done", "0");
    await setSetting(env, "sweep_removed", "0");
  }
  const st = await getSettings(env);
  const rows = ((await env.DB.prepare("SELECT user_id FROM community_ok WHERE user_id > ? ORDER BY user_id LIMIT ?").bind(last, SWEEP_BATCH).all()).results) || [];
  let removed = 0;
  let error = "";
  for (let i = 0; i < rows.length; i += 7) {
    await Promise.all(rows.slice(i, i + 7).map(async (r) => {
      const c = await checkCommunity(env, r.user_id);
      if (c.error) error = c.error;
      else if (!c.member) {
        await markLeft(env, r.user_id);
        removed++;
      }
    }));
  }
  if (error) {
    return send(env, adminId, `⚠️ Check stopped: ${error}\n\nMake sure the bot is an admin of the channel, then tap again.`, {
      reply_markup: { inline_keyboard: [[{ text: "🔍 Try again", callback_data: "adm_sweep" }]] },
    });
  }
  const done = Number(st.sweep_done || 0) + rows.length;
  const gone = Number(st.sweep_removed || 0) + removed;
  if (rows.length < SWEEP_BATCH) {
    await setSetting(env, "sweep_last", "0");
    return send(env, adminId, `✅ Check finished. Verified users checked: ${done}. Removed (left the channel): ${gone}.`);
  }
  await setSetting(env, "sweep_last", String(rows[rows.length - 1].user_id));
  await setSetting(env, "sweep_done", String(done));
  await setSetting(env, "sweep_removed", String(gone));
  return send(env, adminId, `🔍 Checked ${done} of about ${st.sweep_total || "?"} so far. Removed: ${gone}.\nTap to continue.`, {
    reply_markup: { inline_keyboard: [[{ text: "🔍 Continue", callback_data: "adm_sweep" }]] },
  });
}

// Admin button: sabhi users ko chupke se "typing" action bhejo. Jisne bot block kiya ya account delete hua, unka error aata hai aur wo mark ho jate hain.
// 30-30 ke batch me (Cloudflare free plan ki limit). Users ko koi message nahi jata.
async function scanBlocked(env, adminId) {
  const BATCH = 30;
  const s = await getSettings(env);
  const last = Number(s.scan_last || 0);
  if (!last) {
    await setSetting(env, "scan_total", String(await count(env, "SELECT COUNT(*) FROM users WHERE COALESCE(inactive, 0) = 0")));
    await setSetting(env, "scan_done", "0");
    await setSetting(env, "scan_found", "0");
  }
  const st = await getSettings(env);
  const rows = ((await env.DB.prepare("SELECT user_id FROM users WHERE COALESCE(inactive, 0) = 0 AND user_id > ? ORDER BY user_id LIMIT ?").bind(last, BATCH).all()).results) || [];
  let found = 0;
  for (let i = 0; i < rows.length; i += 10) {
    await Promise.all(rows.slice(i, i + 10).map(async (r) => {
      const res = await tg(env, "sendChatAction", { chat_id: r.user_id, action: "typing" });
      if (!res.ok && /bot was blocked by the user|user is deactivated/i.test(String(res.description || ""))) found++;
    }));
  }
  await flushInactive(env);
  const done = Number(st.scan_done || 0) + rows.length;
  const total = Number(st.scan_found || 0) + found;
  if (rows.length < BATCH) {
    await setSetting(env, "scan_last", "0");
    return send(env, adminId, `✅ Check finished. Users checked: ${done}. Blocked or deleted found: ${total}.`);
  }
  await setSetting(env, "scan_last", String(rows[rows.length - 1].user_id));
  await setSetting(env, "scan_done", String(done));
  await setSetting(env, "scan_found", String(total));
  return send(env, adminId, `🚫 Checked ${done} of about ${st.scan_total || "?"}. Blocked or deleted so far: ${total}.\nTap to continue.`, {
    reply_markup: { inline_keyboard: [[{ text: "🚫 Continue", callback_data: "adm_scanb" }]] },
  });
}

// Telegram ka "/" menu: chat ke andar alag, bahar alag
const MENU_OUT = [
  { command: "search", description: "Find a partner" },
  { command: "post", description: "Send a post to our channel" },
  { command: "profile", description: "Your badge and progress" },
  { command: "invite", description: "Invite friends, earn Ambassador tag" },
  { command: "feedback", description: "Send feedback to the team" },
  { command: "menu", description: "Refresh the menu buttons" },
  { command: "help", description: "Show commands" },
  { command: "start", description: "Set up your profile" },
];
const MENU_IN = [
  { command: "next", description: "Skip chat" },
  { command: "stop", description: "End the chat" },
  { command: "play", description: "Play games" },
  { command: "report", description: "Report your current partner" },
  { command: "profile", description: "Your badge and progress" },
  { command: "help", description: "Show commands" },
];
async function menuForChat(env, uid, inChat) {
  if (inChat) await tg(env, "setMyCommands", { commands: MENU_IN, scope: { type: "chat", chat_id: uid } });
  else await tg(env, "deleteMyCommands", { scope: { type: "chat", chat_id: uid } }); // wapas bahar wali (global) list
}


// ---------------------------------------------------------------- Admin management (sirf owner)

async function viewAdminList(env) {
  const rows = ((await env.DB.prepare("SELECT user_id, perms FROM admins ORDER BY ts").all()).results) || [];
  const text = [
    "<b>Admins</b>",
    "",
    "Owner: " + adminIds(env).map((i) => `<code>${i}</code>`).join(", "),
    "",
    ...(rows.length ? rows.map((r) => `<code>${r.user_id}</code>: ${permLabels(r.perms)}`) : ["No other admins yet. Add one with /addadmin &lt;id&gt;."]),
  ].join("\n");
  return { text, kb: adminKb([...rows.map((r) => [{ text: `✏️ ${r.user_id}`, callback_data: `adm_pe_${r.user_id}` }]), backRow]) };
}

async function viewAdminPerms(env, uid) {
  const row = await env.DB.prepare("SELECT perms FROM admins WHERE user_id = ?").bind(uid).first();
  if (!row) return { text: "Admin not found.", kb: adminKb([[{ text: "Admins", callback_data: "adm_pl" }]]) };
  const on = new Set(String(row.perms || "").split(",").filter(Boolean));
  const u = await env.DB.prepare("SELECT username FROM users WHERE user_id = ?").bind(uid).first();
  const keys = Object.keys(PERMS);
  const rows = [];
  for (let i = 0; i < keys.length; i += 2) rows.push(keys.slice(i, i + 2).map((k) => ({ text: `${on.has(k) ? "✅" : "⬜"} ${PERMS[k]}`, callback_data: `adm_pt_${uid}_${k}` })));
  rows.push([{ text: "⭐ Moderator preset", callback_data: `adm_pm_${uid}` }, { text: "💾 Done", callback_data: `adm_pdone_${uid}` }]);
  rows.push([{ text: "🗑 Remove admin", callback_data: `adm_pdel_${uid}` }, { text: "Back", callback_data: "adm_pl" }]);
  return { text: `<b>Permissions</b> for <code>${uid}</code>${u && u.username ? " (@" + esc(u.username) + ")" : ""}\n\nTap to turn each one on or off. Tap Done to save and tell them.`, kb: adminKb(rows) };
}

async function setAdminPerms(env, uid, perms) {
  await env.DB.prepare("UPDATE admins SET perms = ? WHERE user_id = ?").bind([...perms].filter((k) => PERMS[k]).join(","), uid).run();
  await loadStaff(env, true);
}

async function onAdminManageCallback(env, userId, chatId, mid, data, edit) {
  const parts = data.split("_");
  const uid = Number(parts[2]);
  if (data === "adm_pl") return editView(env, chatId, mid, await viewAdminList(env));
  if (!uid) return;
  if (data.startsWith("adm_pe_")) return editView(env, chatId, mid, await viewAdminPerms(env, uid));
  const row = await env.DB.prepare("SELECT perms FROM admins WHERE user_id = ?").bind(uid).first();
  if (!row) return edit("Admin not found.");
  const cur = new Set(String(row.perms || "").split(",").filter(Boolean));
  if (data.startsWith("adm_pt_")) {
    const k = data.slice(`adm_pt_${uid}_`.length);
    if (!PERMS[k]) return;
    if (cur.has(k)) cur.delete(k); else cur.add(k);
    await setAdminPerms(env, uid, cur);
    return editView(env, chatId, mid, await viewAdminPerms(env, uid));
  }
  if (data.startsWith("adm_pm_")) {
    await setAdminPerms(env, uid, new Set(MOD_PRESET));
    return editView(env, chatId, mid, await viewAdminPerms(env, uid));
  }
  if (data.startsWith("adm_pdone_")) {
    await logAction(env, userId, "admin-perms", uid, permLabels([...cur].join(",")));
    await send(env, uid, `You are now a Nexus admin 🎉\nYour permissions: ${permLabels([...cur].join(","))}\n\nOpen /admin to start.`);
    return edit(`✅ Saved for ${uid}. Permissions: ${permLabels([...cur].join(","))}`);
  }
  if (data.startsWith("adm_pdel_")) {
    await env.DB.prepare("DELETE FROM admins WHERE user_id = ?").bind(uid).run();
    await loadStaff(env, true);
    await logAction(env, userId, "admin-remove", uid, "");
    await send(env, uid, "Your Nexus admin access was removed.");
    return editView(env, chatId, mid, await viewAdminList(env));
  }
}

async function viewLog(env) {
  const rows = ((await env.DB.prepare("SELECT ts, admin_id, action, target, detail FROM admin_log ORDER BY id DESC LIMIT 20").all()).results) || [];
  const lines = rows.map((r) => `${fmt(r.ts)}\n  ${r.admin_id ? "<code>" + r.admin_id + "</code>" : "auto"} · ${esc(r.action)}${r.target ? " · user <code>" + r.target + "</code>" : ""}${r.detail ? " · " + esc(r.detail) : ""}`);
  return { text: ["<b>Admin log</b> (last 20)", "", ...(lines.length ? lines : ["Nothing yet."])].join("\n"), kb: adminKb([backRow]) };
}

// true agar user aage badh sakta hai
async function gate(env, user, chatId, profile, input = {}) {
  const admin = isAdmin(env, user.id);
  if (profile && profile.banned && !admin) {
    if (profile.ban_until && profile.ban_until <= nowSec()) {
      await liftBan(env, user.id, "Your ban has ended and you can use the bot again. Please follow the rules to avoid another ban.");
      profile.banned = 0;
    } else {
      await handleBanned(env, user, chatId, profile, input);
      return false;
    }
  }
  if (profile && profile.restrict_until && !admin) {
    const t0 = nowSec();
    if (profile.restrict_until > t0) {
      await send(env, chatId, `🚫 You are restricted for now.\nTime left: ${timeLeft(profile.restrict_until - t0)}`);
      return false;
    }
    await env.DB.prepare("UPDATE users SET restrict_until = 0 WHERE user_id = ?").bind(user.id).run();
    profile.restrict_until = 0;
    await send(env, chatId, "✅ Your restriction has ended. Please follow the rules to avoid another one.");
  }
  const s = await getSettings(env);
  if (s.maintenance === "1" && !admin) {
    await send(env, chatId, "The bot is under maintenance. Please try again in a little while.");
    return false;
  }
  if (!(await communityGate(env, user, chatId, profile, input, s))) return false;
  if (profile) {
    const t = nowSec();
    if (!profile.last_seen || t - profile.last_seen > 300) {
      await env.DB.prepare("UPDATE users SET last_seen = ? WHERE user_id = ?").bind(t, user.id).run();
    }
    if (profile.inactive || profile.remind_count) await env.DB.prepare("UPDATE users SET inactive = 0, remind_count = 0 WHERE user_id = ?").bind(user.id).run();
    const today = dayKey(t);
    if (profile.last_active_day !== today) {
      const streak = profile.last_active_day === dayKey(t - 86400) ? (profile.streak || 0) + 1 : 1;
      await env.DB.prepare("UPDATE users SET streak = ?, last_active_day = ? WHERE user_id = ?").bind(streak, today, user.id).run();
      const so = tierIndex(STREAK_TIERS, profile.streak || 0), sn = tierIndex(STREAK_TIERS, streak);
      if (sn > so && sn >= 0) await notify(env, user.id, `🔥 ${streak}-day streak! You earned the ${STREAK_TIERS[sn][1]} badge. Keep it going!`);
    }
  }
  return true;
}

// ---------------------------------------------------------------- Commands

const ADMIN_COMMANDS = ["admin", "stats", "user", "ban", "unban", "broadcast", "pinall", "unpinall", "warn", "feedbacks", "invites", "health", "link", "sources", "users", "addadmin", "admins", "removeadmin", "log"];
// kaunsa command kis permission se
const CMD_PERM = { admin: "any", stats: "stats", invites: "stats", health: "stats", sources: "stats", link: "stats", users: "reports", user: "reports", warn: "reports", feedbacks: "feedback", ban: "ban", unban: "ban_full", broadcast: "broadcast", pinall: "broadcast", unpinall: "broadcast", addadmin: "owner", admins: "owner", removeadmin: "owner", log: "owner" };

async function onCommand(env, msg, pre) {
  const chatId = msg.chat.id;
  const user = msg.from;
  const m = msg.text.match(/^\/(\w+)(?:@\w+)?(?:\s+([\s\S]*))?$/);
  if (!m) return;
  const cmd = m[1].toLowerCase();
  const arg = (m[2] || "").trim();

  if (ADMIN_COMMANDS.includes(cmd)) {
    if (!isAdmin(env, user.id)) return; // sirf admin ko dikhta hai
    const need = CMD_PERM[cmd];
    const okPerm = need === "any" ? true : need === "owner" ? isOwner(env, user.id) : need === "ban" ? can(env, user.id, "ban_basic") || can(env, user.id, "ban_full") : can(env, user.id, need);
    if (!okPerm) return send(env, chatId, need === "owner" ? "Only the owner can do this." : "Not allowed. You do not have the permission for this.");
  }

  if (cmd === "start") {
    const profile = await getProfile(env, user.id);
    const refm = arg.match(/^r_([a-z0-9]{6,12})$/i);
    const srcm = arg.match(/^src_([a-z0-9_-]{1,40})$/i);
    if (!isComplete(profile)) {
      if (refm) await recordReferral(env, user.id, refm[1].toLowerCase());
      // user kahan se aaya: src_NAAM link se, dost ke invite se ("invite"), ya seedha ("direct")
      const source = srcm ? srcm[1].toLowerCase() : refm ? "invite" : "direct";
      await env.DB.prepare("INSERT OR IGNORE INTO user_sources (user_id, source, ts) VALUES (?, ?, ?)").bind(user.id, source, nowSec()).run();
    }
    if (isComplete(profile)) {
      await setField(env, user, "username", user.username ?? null);
      await send(env, chatId, `**Welcome back to Nexus Anonymous Chat!** 🌍\nYour badge: ${badgeText(profile)}\n\nUse the buttons below:`, { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
      if (!comm_ok_already(profile)) await sendCommunity(env, chatId); // join kar chuka ho to dobara nahi
      if (refm) return showInvite(env, user.id, chatId); // dost ka link khola to apna alag link dikhao
      return;
    }
    const keyboard = {
      inline_keyboard: [
        [{ text: "Male", callback_data: "gender_Male" }, { text: "Female", callback_data: "gender_Female" }],
        [{ text: "Other", callback_data: "gender_Other" }],
      ],
    };
    return send(env, chatId, "**Welcome to Nexus Anonymous Chat!** 🌍\n\nMeet people from around the world.\nChat kindly to earn badges: 🔰 Popularity and 🔥 Streak\n\nPlease select your **Gender**:", { reply_markup: keyboard, parse_mode: "Markdown" });
  }

  if (cmd === "search") return searchPartner(env, user.id, chatId, pre);
  if (cmd === "stop") return stopChat(env, user.id, chatId, pre);
  if (cmd === "next") return nextPartner(env, user.id, chatId, pre);
  if (cmd === "play") return handlePlay(env, user.id, chatId);
  if (cmd === "menu") return showMenu(env, user.id, chatId);
  if (cmd === "feedback") return startFeedback(env, user.id, chatId);
  if (cmd === "users") {
    let page = 0;
    let src = null;
    for (const t of arg.trim().split(/\s+/).filter(Boolean)) {
      if (/^\d+$/.test(t)) page = Number(t) - 1;
      else src = t.toLowerCase();
    }
    const v = await viewUsers(env, page, src);
    return send(env, chatId, v.text, { parse_mode: "HTML", reply_markup: v.kb });
  }
  if (cmd === "link") {
    const tag = arg.trim().toLowerCase().replace(/[^a-z0-9_-]/g, "").slice(0, 40);
    const uname = await getBotUsername(env);
    if (tag === "old") return send(env, chatId, 'The name "old" is reserved. Please use another name.');
    if (!tag) return send(env, chatId, "Make a tracking link for any place you share the bot.\nUsage: /link name\nExample: /link botlist\nThen use /sources to see how many users came from each link.");
    if (!uname) return send(env, chatId, "Could not read the bot username right now. Try again in a moment.");
    return send(env, chatId, `Link for "${tag}":\nhttps://t.me/${uname}?start=src_${tag}\n\nUse a different name for each place (a channel, a group, an ad swap). See results with /sources.`);
  }
  if (cmd === "sources") {
    const d = Number(arg.trim());
    const v = await viewSources(env, d > 0 && d <= 365 ? Math.floor(d) : 0);
    return send(env, chatId, v.text, { parse_mode: "HTML", reply_markup: v.kb });
  }
  if (cmd === "health") {
    // Kitna time lag raha hai: database ka ek call aur Telegram ka ek call (milliseconds)
    const a0 = Date.now(); await env.DB.prepare("SELECT 1 AS x").first(); const d1 = Date.now() - a0;
    const b0 = Date.now(); await env.DB.prepare("SELECT 1 AS x").first(); const d2 = Date.now() - b0;
    const c0 = Date.now(); await tg(env, "getMe", {}); const t1 = Date.now() - c0;
    return send(env, chatId, `Health check\nDatabase call: ${d1} ms (then ${d2} ms)\nTelegram API call: ${t1} ms\nVersion: ${CODE_VERSION}\n\nGood: database under 50 ms. If it is 150 ms or more, turn on Smart Placement in Cloudflare.`);
  }
  if (cmd === "invite") return showInvite(env, user.id, chatId);
  if (cmd === "invites") {
    const total = await count(env, "SELECT COUNT(*) FROM referrals");
    const counted = await count(env, "SELECT COUNT(*) FROM referrals WHERE status = 'counted'");
    const amb = await count(env, "SELECT COUNT(*) FROM users WHERE ambassador = 1");
    const { results } = await env.DB.prepare("SELECT inviter_id, SUM(CASE WHEN status = 'counted' THEN 1 ELSE 0 END) AS c, COUNT(*) AS t FROM referrals GROUP BY inviter_id ORDER BY c DESC, t DESC LIMIT 10").all();
    const lines = results.map((r) => `<code>${r.inviter_id}</code>: ${r.c} counted / ${r.t} joined`);
    return send(env, chatId, ["<b>Invites</b>", `Joined via invite: ${total}   Counted: ${counted}   Ambassadors: ${amb}`, "", "Top inviters:", ...(lines.length ? lines : ["No invites yet."])].join("\n"), { parse_mode: "HTML" });
  }
  if (cmd === "feedbacks" && isAdmin(env, user.id)) {
    const v = await viewFeedback(env);
    return send(env, chatId, v.text, { parse_mode: "HTML", reply_markup: v.kb });
  }
  if (cmd === "hidemenu") return hideMenu(env, user.id, chatId);
  if (cmd === "profile") {
    const p = pre || (await getProfile(env, user.id));
    if (!isComplete(p)) return send(env, chatId, "Please complete your profile first by typing /start");
    await sendBadgeAlbum(env, chatId);
    return send(env, chatId, [
      "👤 Your profile",
      `Badge: ${badgeText(p)}`,
      "",
      badgeLadderText(p),
      "",
      `Gender: ${p.gender}   Age: ${p.age}`,
      `Language: ${p.language}`,
      `Saved partners: ${await savedCount(env, user.id)}/${MAX_SAVED}`,
      `Your ID: <code>${user.id}</code> (tap to copy)`,
    ].join("\n"), { reply_markup: kbOf(p), parse_mode: "HTML" });
  }
  if (cmd === "post") return startPost(env, user, chatId, pre || (await getProfile(env, user.id)));
  if (cmd === "cancel") {
    await clearState(env, user.id);
    return send(env, chatId, "Cancelled.", { reply_markup: MAIN_KEYBOARD });
  }
  if (cmd === "myid") return send(env, chatId, `🆔 Your Telegram ID: <code>${user.id}</code>\n(tap the number to copy it)`, { parse_mode: "HTML", reply_markup: pre ? kbOf(pre) : MAIN_KEYBOARD });

  if (cmd === "help") {
    return send(env, chatId, [
      "**Commands**",
      "/start - set up your profile",
      "/search - find a partner",
      "/next - skip to a new partner",
      "/play - play games with your partner",
      "/menu - refresh the menu buttons (hide or show them with the keyboard icon)",
      "/post - send a post to our channel",
      "/feedback - send feedback to the team",
      "/invite - invite friends and earn the Ambassador tag",
      "/profile - see your badge and progress",
      "/stop - end the chat or stop searching",
      "/report - report your current partner and end the chat",
      "/myid - show your Telegram ID",
      "",
      `Use the ${BTN_NEXT} button to skip to someone new.`,
    ].join("\n"), { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
  }

  if (cmd === "report") {
    const partnerId = await getPartner(env, user.id);
    if (!partnerId) return send(env, chatId, "You are not in an active chat.", { reply_markup: MAIN_KEYBOARD });
    await recordReport(env, user.id, partnerId, REASONS.rp);
    await send(env, chatId, "✅ Report received. Our team will look into it. Thank you.");
    return stopChat(env, user.id, chatId);
  }

  // ---- admin
  if (cmd === "admin") return sendView(env, chatId, await viewHome(env, user.id));
  if (cmd === "stats") return sendView(env, chatId, await viewDashboard(env));

  if (cmd === "user") {
    const id = Number(arg);
    if (!id) return send(env, chatId, "Usage: /user <id>");
    return sendView(env, chatId, await viewUserCard(env, id));
  }

  if (cmd === "ban") {
    const mm = arg.match(/^(\d+)\s*([\s\S]*)$/);
    if (!mm) return send(env, chatId, "Usage: /ban <id> [reason]");
    const id = Number(mm[1]);
    if (isAdmin(env, id)) return send(env, chatId, "You cannot ban an admin.");
    if (!(await getProfile(env, id))) return send(env, chatId, "User not found.");
    const why = await banRightError(env, user.id, id);
    if (why) return send(env, chatId, why);
    const reason = mm[2].trim() || "Banned by admin";
    const res = await banUser(env, id, reason);
    await logAction(env, user.id, "ban", id, `${res.label}: ${reason}`);
    return send(env, chatId, `User ${id} has been banned (${res.label}).`);
  }

  if (cmd === "warn") {
    const wm = arg.match(/^(\d+)\s*([\s\S]*)$/);
    if (!wm) return send(env, chatId, "Usage: /warn <id> <your message>\nExample: /warn 123456 We received a report about vulgar language in your chats.");
    return startWarn(env, user.id, chatId, Number(wm[1]), wm[2]);
  }

  if (cmd === "unban") {
    const id = Number(arg);
    if (!id) return send(env, chatId, "Usage: /unban <id>");
    if (!(await getProfile(env, id))) return send(env, chatId, "User not found.");
    await unbanUser(env, id);
    await logAction(env, user.id, "unban", id, "");
    return send(env, chatId, `User ${id} has been unbanned.`);
  }

  if (cmd === "addadmin") {
    const id = Number(arg);
    if (!id) return send(env, chatId, "Usage: /addadmin <id>\nThe person must have opened the bot once (/start). They can send /myid to get their ID.");
    if (isOwner(env, id)) return send(env, chatId, "That ID is already an owner.");
    if (!(await env.DB.prepare("SELECT 1 AS x FROM users WHERE user_id = ?").bind(id).first())) return send(env, chatId, "That user has not started the bot yet. Ask them to open the bot and press /start first.");
    await env.DB.prepare("INSERT OR IGNORE INTO admins (user_id, perms, added_by, ts) VALUES (?, '', ?, ?)").bind(id, user.id, nowSec()).run();
    await loadStaff(env, true);
    await logAction(env, user.id, "admin-add", id, "");
    return sendView(env, chatId, await viewAdminPerms(env, id));
  }
  if (cmd === "admins") return sendView(env, chatId, await viewAdminList(env));
  if (cmd === "removeadmin") {
    const id = Number(arg);
    if (!id) return send(env, chatId, "Usage: /removeadmin <id>");
    const r = await env.DB.prepare("DELETE FROM admins WHERE user_id = ?").bind(id).run();
    await loadStaff(env, true);
    if (!r.meta || !r.meta.changes) return send(env, chatId, "That ID is not an admin.");
    await logAction(env, user.id, "admin-remove", id, "");
    await send(env, id, "Your Nexus admin access was removed.");
    return send(env, chatId, `Admin ${id} removed.`);
  }
  if (cmd === "log") return sendView(env, chatId, await viewLog(env));
  if (cmd === "broadcast") return onBroadcastCommand(env, msg, arg);
  if (cmd === "pinall") return onPinAllCommand(env, msg);
  if (cmd === "unpinall") return onUnpinAllCommand(env, msg);
}

// ---------------------------------------------------------------- Messages

function detectMedia(msg) {
  if (msg.photo && msg.photo.length) return ["photo", msg.photo[msg.photo.length - 1].file_id];
  if (msg.video) return ["video", msg.video.file_id];
  if (msg.video_note) return ["video_note", msg.video_note.file_id];
  if (msg.animation) return ["animation", msg.animation.file_id]; // GIF, document se pehle check hota hai
  if (msg.sticker) return ["sticker", msg.sticker.file_id];
  if (msg.document) return ["document", msg.document.file_id];
  if (msg.voice) return ["voice", msg.voice.file_id];
  if (msg.audio) return ["audio", msg.audio.file_id];
  return null;
}

async function onMessage(env, msg) {
  if (!msg.from || !msg.chat) return;
  if (msg.chat.type && msg.chat.type !== "private") return;
  const chatId = msg.chat.id;
  const userId = msg.from.id;
  const text = LEGACY_BTN[msg.text] ?? msg.text;

  const isCmd = !!(text && text.startsWith("/"));
  const [profile, st] = await Promise.all([getProfile(env, userId), isCmd ? null : getState(env, userId), getSettings(env)]); // settings bhi saath me (cache garam)
  if (!(await gate(env, msg.from, chatId, profile, { text, st }))) return;

  if (isCmd) return onCommand(env, msg, profile);

  // Underage report likhne ka intezaar (text zaroori, screenshot optional)
  if (st && st.kind === "ua") {
    if (text && BUTTONS.includes(text)) await clearState(env, userId);
    else return handleUaReport(env, msg, st);
  }
  if (st && st.kind === "rename") {
    if (!text || BUTTONS.includes(text)) await clearState(env, userId);
    else {
      const nick = text.replace(/[*_`\[\]]/g, "").trim().slice(0, 20);
      if (!nick) return send(env, chatId, "Please send a valid nickname.");
      await env.DB.prepare("UPDATE saved_partners SET nickname = ? WHERE user_id = ? AND partner_id = ?").bind(nick, userId, Number(st.data)).run();
      await clearState(env, userId);
      return send(env, chatId, `✅ Renamed to ${nick}.`, { reply_markup: MAIN_KEYBOARD });
    }
  }
  if (st && st.kind === "post") {
    if ((text && BUTTONS.includes(text)) || (profile && profile.chat_partner)) await clearState(env, userId); // chat shuru ho gayi to message partner ko jaaye
    else return handlePostText(env, msg);
  }
  if (st && st.kind === "fbk") {
    if (!text || BUTTONS.includes(text)) await clearState(env, userId);
    else return handleFeedbackText(env, msg, st);
  }
  if (st && st.kind === "warn" && can(env, userId, "reports")) {
    if (!text || BUTTONS.includes(text)) await clearState(env, userId);
    else return startWarn(env, userId, chatId, Number(st.data), text);
  }
  if (st && st.kind === "fbr" && can(env, userId, "feedback")) {
    if (!text || BUTTONS.includes(text)) await clearState(env, userId);
    else return handleFeedbackReply(env, msg, st);
  }

  if (text === BTN_NEXT) return nextPartner(env, userId, chatId, profile);
  if (text === BTN_STOP) return stopChat(env, userId, chatId, profile);

  if (text === BTN_SAVE) return onSavePressed(env, userId, chatId);
  if (text === BTN_SAVED) return showSaved(env, userId, chatId);
  if (text === BTN_PLAY) return handlePlay(env, userId, chatId);
  if (text === BTN_HIDE) return hideMenu(env, userId, chatId);
  if (text === BTN_SEARCH) return searchPartner(env, userId, chatId, profile);
  if (text === BTN_PROFILE) return onCommand(env, { ...msg, text: "/profile" }, profile);
  if (text === BTN_FEEDBACK) return startFeedback(env, userId, chatId);
  if (text === BTN_ID) return onCommand(env, { ...msg, text: "/myid" }, profile);
  if (text === BTN_INVITE) return showInvite(env, userId, chatId);

  // Normal chat message (partner ka pata profile se hi mil gaya, alag query nahi)
  const partnerId = profile ? profile.chat_partner : null;
  if (!partnerId) {
    return send(env, chatId, `Type /search or press ${BTN_NEXT} to find someone first.`, { reply_markup: MAIN_KEYBOARD });
  }

  if (text) {
    if (hasLink(msg)) return handleLinkMessage(env, userId, chatId, partnerId, text);
    const rx = await replyExtra(env, msg, userId);
    const sr = await send(env, partnerId, text, rx);
    if (await partnerGone(env, userId, partnerId, sr)) return;
    await rememberRelay(env, chatId, msg.message_id, partnerId, sr);
    return;
  }

  const media = detectMedia(msg);
  if (!media) {
    return send(env, chatId, "This type of message is not supported.", { reply_markup: MAIN_KEYBOARD });
  }
  const s = await getSettings(env);
  if (s.media_off === "1") {
    return send(env, chatId, "Media sharing is currently disabled. You can only send text.", { reply_markup: MAIN_KEYBOARD });
  }

  const [kind, fileId] = media;
  const cat = CAT_OF[kind];
  const name = CAT_NAME[cat];
  const state = await getConsent(env, userId, partnerId, cat);

  if (state === "accepted") {
    const mr = await sendMedia(env, partnerId, kind, fileId, await replyExtra(env, msg, userId));
    if (await partnerGone(env, userId, partnerId, mr)) return;
    await rememberRelay(env, chatId, msg.message_id, partnerId, mr);
  } else if (state === "declined") {
    await send(env, chatId, `Your partner has not allowed ${CAT_PLURAL[cat]} in this chat.`, { reply_markup: MAIN_KEYBOARD });
  } else if (state === "pending") {
    const waiting = await count(env, "SELECT COUNT(*) FROM media_pending WHERE sender_id = ? AND receiver_id = ? AND cat = ?", userId, partnerId, cat);
    if (waiting >= cfg(env, "MAX_PENDING_MEDIA")) {
      return send(env, chatId, "Too many items are waiting for approval. Please wait for your partner's response.", { reply_markup: MAIN_KEYBOARD });
    }
    await env.DB.prepare("INSERT INTO media_pending (sender_id, receiver_id, cat, kind, file_id) VALUES (?, ?, ?, ?, ?)").bind(userId, partnerId, cat, kind, fileId).run();
    await send(env, chatId, `Still waiting for your partner's approval. Your ${name} will be sent once accepted.`, { reply_markup: MAIN_KEYBOARD });
  } else {
    await env.DB.batch([
      env.DB.prepare("INSERT OR REPLACE INTO media_consent (sender_id, receiver_id, cat, state) VALUES (?, ?, ?, 'pending')").bind(userId, partnerId, cat),
      env.DB.prepare("DELETE FROM media_pending WHERE sender_id = ? AND receiver_id = ? AND cat = ?").bind(userId, partnerId, cat),
      env.DB.prepare("INSERT INTO media_pending (sender_id, receiver_id, cat, kind, file_id) VALUES (?, ?, ?, ?, ?)").bind(userId, partnerId, cat, kind, fileId),
    ]);
    const keyboard = {
      inline_keyboard: [[{ text: "Accept", callback_data: `m_acc_${cat}_${userId}` }, { text: "Decline", callback_data: `m_dec_${cat}_${userId}` }]],
    };
    await send(env, partnerId, `**Your partner wants to send you a ${name}.** Do you want to accept?\n\nIf you accept, further ${CAT_PLURAL[cat]} in this chat will be delivered without asking.`, { reply_markup: keyboard, parse_mode: "Markdown" });
    await send(env, chatId, `**Request sent to your partner.**`, { reply_markup: MAIN_KEYBOARD, parse_mode: "Markdown" });
  }
}

// ---------------------------------------------------------------- Buttons (callbacks)

async function onCallback(env, cq) {
  const data = cq.data || "";
  const user = cq.from;
  const userId = user.id;
  const msg = cq.message;
  const chatId = msg ? msg.chat.id : userId;
  const mid = msg ? msg.message_id : undefined;
  const edit = (text, extra) => editText(env, chatId, mid, text, extra);
  const answer = (text, alert) => tg(env, "answerCallbackQuery", { callback_query_id: cq.id, ...(text ? { text, show_alert: !!alert } : {}) });

  const profile = await getProfile(env, userId);
  if (!(await gate(env, user, chatId, profile, { data }))) {
    return answer();
  }

  if (data === "comm_check") return onCommunityCheck(env, user, chatId, mid, answer, edit);

  if (data.startsWith("post_ok_") || data.startsWith("post_no_")) return onPostDecision(env, user, data, answer);

  // ---- admin buttons
  if (data.startsWith("adm_") || data.startsWith("bc_")) {
    if (!isAdmin(env, userId)) return answer("Not authorised", true);
    if (!admAllowed(env, userId, data) && !(isOwner(env, userId) && /^adm_p(l|e|t|m|done|del)(_|$)/.test(data))) return answer("You do not have permission for this.", true);
    await answer();
    if (/^adm_p(l|e|t|m|done|del)(_|$)/.test(data)) return onAdminManageCallback(env, userId, chatId, mid, data, edit);
    const parts = data.split("_");
    const id = Number(parts[2]);

    if (data === "adm_close") return tg(env, "deleteMessage", { chat_id: chatId, message_id: mid });
    if (data === "adm_home") return editView(env, chatId, mid, await viewHome(env, userId));
    if (data === "adm_dash") return editView(env, chatId, mid, await viewDashboard(env));
    if (data === "adm_users") return editView(env, chatId, mid, await viewUsers(env));
    if (data === "adm_banned") return editView(env, chatId, mid, await viewBanned(env));
    if (data === "adm_reports") return editView(env, chatId, mid, await viewReports(env));
    if (data === "adm_bc") return editView(env, chatId, mid, await viewBroadcast(env));
    if (data === "adm_set") return editView(env, chatId, mid, await viewSettings(env));
    if (data === "adm_fb") return editView(env, chatId, mid, await viewFeedback(env));
    if (data === "adm_src") return editView(env, chatId, mid, await viewSources(env, 0));
    if (data.startsWith("adm_up_")) {
      const up = data.split("_");
      return editView(env, chatId, mid, await viewUsers(env, Number(up[2]) || 0, up.slice(3).join("_") || null));
    }
    if (data === "adm_src7") return editView(env, chatId, mid, await viewSources(env, 7));
    if (data.startsWith("adm_warn_")) return startWarn(env, userId, chatId, id);
    if (data === "adm_wcancel") {
      await clearState(env, userId);
      return edit("Warning cancelled. Nothing was sent.");
    }
    if (data === "adm_wsend") {
      const st = await getState(env, userId);
      let d = null;
      try { d = JSON.parse((st && st.data) || "null"); } catch (e) {}
      if (!st || st.kind !== "warnp" || !d) return edit("This preview has expired. Use /warn again.");
      await clearState(env, userId);
      await notify(env, d.uid, buildWarning(d.middle)); // user chat me ho to chat ke baad milega
      await env.DB.prepare("INSERT INTO warnings (user_id, admin_id, text, ts) VALUES (?, ?, ?, ?)").bind(d.uid, userId, d.middle, nowSec()).run();
      await logAction(env, userId, "warn", d.uid, d.middle.slice(0, 80));
      return edit(`✅ Warning sent to user ${d.uid}.`);
    }
    if (data.startsWith("adm_fr_")) {
      const fb = await env.DB.prepare("SELECT id FROM feedback WHERE id = ?").bind(id).first();
      if (!fb) return send(env, chatId, "Feedback not found.");
      await setState(env, userId, "fbr", String(id));
      return send(env, chatId, `Send your reply for feedback #${id} now (one message). /cancel to stop.`);
    }

    if (data === "adm_tog_maint") {
      const s = await getSettings(env);
      await setSetting(env, "maintenance", s.maintenance === "1" ? "0" : "1");
      await logAction(env, userId, "maintenance", null, s.maintenance === "1" ? "off" : "on");
      return editView(env, chatId, mid, await viewSettings(env));
    }
    if (data === "adm_tog_adsup" || data === "adm_tog_adsdn") {
      const s = await getSettings(env);
      const cur = adsPerDay(s);
      const next = Math.min(AD_PER_DAY_MAX, Math.max(1, cur + (data === "adm_tog_adsup" ? 1 : -1)));
      if (next !== cur) {
        await setSetting(env, "ads_per_day", String(next));
        await logAction(env, userId, "ads-per-day", null, String(next));
        return editView(env, chatId, mid, await viewSettings(env));
      }
      return;
    }
    if (data === "adm_tog_adsno") return;
    if (data === "adm_tog_ads") {
      const s = await getSettings(env);
      const on = s.ads_on === "1";
      await setSetting(env, "ads_on", on ? "0" : "1");
      await logAction(env, userId, "ads", null, on ? "off" : "on");
      return editView(env, chatId, mid, await viewSettings(env));
    }
    if (data === "adm_tog_remind") {
      const s = await getSettings(env);
      const on = s.remind_on === "1";
      await setSetting(env, "remind_on", on ? "0" : "1");
      await logAction(env, userId, "reminders", null, on ? "off" : "on");
      return editView(env, chatId, mid, await viewSettings(env));
    }
    if (data === "adm_sweep") return sweepMembers(env, userId);
    if (data === "adm_scanb") return scanBlocked(env, userId);
    if (data === "adm_clrchats") return clearStuckChats(env, userId);
    if (data === "adm_tog_comm") {
      const s = await getSettings(env);
      if (s.community_required !== "1") {
        // ON karne se pehle check: bot channel ka member check kar paa raha hai?
        const t = await checkCommunity(env, userId);
        if (t.error) {
          await send(env, chatId, `Not turned ON. The bot cannot check the channel (${communityChat(env) || "not set"}).\n\nReason: ${t.error}\n\nMake the bot an admin of the channel and try again.`);
          return editView(env, chatId, mid, await viewSettings(env));
        }
        await setSetting(env, "community_required", "1");
        await logAction(env, userId, "community-required", null, "on");
        await setSetting(env, "community_err_sent", "0");
        commBrokenUntil = 0;
      } else {
        await setSetting(env, "community_required", "0");
        await logAction(env, userId, "community-required", null, "off");
      }
      return editView(env, chatId, mid, await viewSettings(env));
    }
    if (data === "adm_tog_media") {
      const s = await getSettings(env);
      await setSetting(env, "media_off", s.media_off === "1" ? "0" : "1");
      return editView(env, chatId, mid, await viewSettings(env));
    }

    if (data.startsWith("adm_u_")) return editView(env, chatId, mid, await viewUserCard(env, id));
    if (data.startsWith("adm_ban_")) {
      if (isAdmin(env, id)) return answer("You cannot ban an admin", true);
      const why = await banRightError(env, userId, id);
      if (why) return send(env, chatId, why);
      if (await getProfile(env, id)) {
        const res = await banUser(env, id, "Banned by admin");
        await logAction(env, userId, "ban", id, res.label);
      }
      return editView(env, chatId, mid, await viewUserCard(env, id));
    }
    if (data.startsWith("adm_unban_")) {
      if (await getProfile(env, id)) await unbanUser(env, id);
      await logAction(env, userId, "unban", id, "");
      return editView(env, chatId, mid, await viewUserCard(env, id));
    }

    if (data.startsWith("adm_apok_")) {
      if (await getProfile(env, id)) await unbanUser(env, id);
      await env.DB.prepare("UPDATE appeals SET status = 'approved' WHERE user_id = ? AND status = 'open'").bind(id).run();
      await logAction(env, userId, "appeal-approved", id, "unbanned");
      return edit(`Appeal approved. User ${id} has been unbanned.`);
    }
    if (data.startsWith("adm_apno_")) {
      await env.DB.prepare("UPDATE users SET appeal_state = 2 WHERE user_id = ?").bind(id).run();
      await env.DB.prepare("UPDATE appeals SET status = 'rejected' WHERE user_id = ? AND status = 'open'").bind(id).run();
      await send(env, id, "Your appeal was reviewed. The ban stays in place.");
      await logAction(env, userId, "appeal-rejected", id, "");
      return edit(`Appeal rejected for user ${id}.`);
    }
    if (data.startsWith("adm_dis_")) return edit(`Report dismissed for user ${id}.`);

    if (data.startsWith("adm_bcstop_")) {
      await env.DB.prepare("UPDATE broadcasts SET status = 'cancelled', finished_at = ? WHERE id = ? AND status = 'running'").bind(nowSec(), id).run();
      return editView(env, chatId, mid, await viewBroadcast(env));
    }

    if (data.startsWith("bc_go_")) {
      const total = await count(env, "SELECT COUNT(*) FROM users WHERE banned = 0 AND COALESCE(inactive, 0) = 0");
      const started = await env.DB.prepare("UPDATE broadcasts SET status = 'running', total = ?, cursor = 0 WHERE id = ? AND status = 'draft' RETURNING id").bind(total, id).first();
      if (!started) return edit("This broadcast was already sent or cancelled.");
      await logAction(env, userId, "broadcast", null, `#${id} to ${total} users`);
      await edit(`Broadcast #${id} started. Sending to ${total} users.\nProgress and the final report will be sent here. You can also check the Broadcast section in /admin.`);
      await processBroadcast(env); // pehla chunk abhi, baaki cron se
      return;
    }
    if (data.startsWith("bc_cancel_")) {
      await env.DB.prepare("UPDATE broadcasts SET status = 'cancelled', finished_at = ? WHERE id = ? AND status = 'draft'").bind(nowSec(), id).run();
      return edit("Broadcast cancelled.");
    }
    return;
  }

  if (data.startsWith("act_next_") || data.startsWith("act_stop_")) {
    const pid = Number(data.split("_")[2]);
    if ((await getPartner(env, userId)) !== pid) return answer("This chat has already ended.");
    await answer();
    return data.startsWith("act_next_") ? nextPartner(env, userId, chatId) : stopChat(env, userId, chatId);
  }

  if (data.startsWith("g_") || data.startsWith("gm_") || data.startsWith("rps_") || data.startsWith("dab_")) return onGameCallback(env, cq, userId, chatId, mid, edit, answer, data);

  await answer();

  // ---- profile setup
  if (data.startsWith("gender_")) {
    const gender = data.split("_")[1];
    await setField(env, user, "gender", gender);
    const keyboard = {
      inline_keyboard: [
        [{ text: "18-22", callback_data: "age_18-22" }, { text: "23-26", callback_data: "age_23-26" }],
        [{ text: "27+", callback_data: "age_27+" }],
      ],
    };
    return edit(`Selected Gender: **${gender}**\n\nNow, select your **Age Group**:`, { reply_markup: keyboard, parse_mode: "Markdown" });
  }

  if (data.startsWith("age_")) {
    const age = data.split("_")[1];
    await setField(env, user, "age", age);
    const keyboard = {
      inline_keyboard: [
        [{ text: "English", callback_data: "lang_English" }, { text: "Spanish", callback_data: "lang_Spanish" }],
        [{ text: "French", callback_data: "lang_French" }, { text: "Arabic", callback_data: "lang_Arabic" }],
        [{ text: "Russian", callback_data: "lang_Russian" }, { text: "Any", callback_data: "lang_Any" }],
      ],
    };
    return edit(`Selected Age: **${age}**\n\nFinally, select your **Language**:`, { reply_markup: keyboard, parse_mode: "Markdown" });
  }

  if (data.startsWith("lang_")) {
    const language = data.split("_")[1];
    await setField(env, user, "language", language);
    await edit("**Profile Setup Complete!**\n\nType `/search` or use the menu below to find a partner.", { parse_mode: "Markdown" });
    await send(env, userId, "Controls menu activated. Use the buttons below.", { reply_markup: MAIN_KEYBOARD });
    if (profile && profile.comm_ok) return;
    return sendCommunity(env, userId);
  }

  // ---- search again (feedback wale message ke report buttons bache rehte hain)
  if (data === "action_search") {
    if (mid) {
      const kb = ((msg.reply_markup && msg.reply_markup.inline_keyboard) || []).filter((r) => !r.some((b) => b.callback_data === "action_search"));
      await tg(env, "editMessageReplyMarkup", { chat_id: chatId, message_id: mid, reply_markup: { inline_keyboard: kb } });
    }
    return searchPartner(env, userId, chatId);
  }

  // ---- feedback type chuna
  if (data.startsWith("fbk_")) {
    const k = data.split("_")[1];
    if (!FB_KINDS[k]) return;
    await setState(env, userId, "fbk", k);
    return edit(`Write your ${FB_KINDS[k]} feedback in one message (at least 10 characters).\nIt goes to the Nexus team with your user ID, never to your chat partner.\nSend /cancel to stop.`);
  }

  // ---- like / dislike (report se bilkul alag)
  if (data.startsWith("lk_") || data.startsWith("dl_")) {
    const pid = Number(data.split("_")[1]);
    if (!pid || pid === userId) return;
    const v = data.startsWith("lk_") ? 1 : -1;
    if (mid) {
      const kb = ((msg.reply_markup && msg.reply_markup.inline_keyboard) || []).filter((r) => !r.some((b) => /^(lk|dl)_/.test(b.callback_data || "")));
      await tg(env, "editMessageReplyMarkup", { chat_id: chatId, message_id: mid, reply_markup: { inline_keyboard: kb } });
    }
    const ins = await env.DB.prepare("INSERT OR IGNORE INTO ratings (rater_id, rated_id, v, day) VALUES (?, ?, ?, ?) RETURNING rater_id").bind(userId, pid, v, dayKey(nowSec())).first();
    if (ins) await applyRating(env, pid, v);
    return;
  }

  // ---- link verification
  if (data.startsWith("lv_")) {
    const idx = Number(data.split("_")[1]);
    const ls = await env.DB.prepare("SELECT * FROM link_state WHERE user_id = ?").bind(userId).first();
    if (!ls || !ls.target || !ls.pending) return edit("This check has expired.");
    const partnerId = await getPartner(env, userId);
    if (!partnerId) return edit("The chat has ended.");
    if (LINK_EMOJI[idx] === ls.target) {
      await send(env, partnerId, ls.pending);
      const sent = ls.sent + 1;
      await env.DB.prepare("UPDATE link_state SET verified = 1, links_left = 1, tries = 0, sent = ?, flagged = ?, pending = NULL, target = NULL WHERE user_id = ?").bind(sent, sent >= 6 ? 1 : 0, userId).run();
      return edit("✅ Verified. Your link was sent.");
    }
    const tries = ls.tries + 1;
    if (tries >= 5) {
      await env.DB.prepare("UPDATE link_state SET tries = ?, flagged = 1, pending = NULL, target = NULL WHERE user_id = ?").bind(tries, userId).run();
      return edit("🚫 Too many wrong answers. Links are blocked for you in this chat.");
    }
    await env.DB.prepare("UPDATE link_state SET tries = ? WHERE user_id = ?").bind(tries, userId).run();
    await edit("❌ Wrong answer. Try again.");
    return sendChallenge(env, userId, chatId, ls.pending);
  }

  // ---- report: pehle sirf ek "Report" button, dabane par reasons
  if (data === "rpt_skip") {
    const st = await getState(env, userId);
    let d = {};
    try { d = JSON.parse((st && st.data) || "{}"); } catch (e) {}
    if (!st || st.kind !== "ua" || d.stage !== "shot") return edit("This report is no longer active.");
    await edit("Sending your report...");
    return finishUaReport(env, userId, d, null);
  }

  if (data.startsWith("rpt_") || data.startsWith("rptb_")) {
    const pid = Number(data.split("_")[1]);
    if (!pid || !mid) return;
    const all = (msg.reply_markup && msg.reply_markup.inline_keyboard) || [];
    const likeRows = all.filter((r) => r.some((b) => /^(lk|dl)_/.test(b.callback_data || "")));
    const keep = all.filter((r) => r.some((b) => b.callback_data === "action_search"));
    const rows = data.startsWith("rptb_")
      ? [[{ text: "⚠️ Report", callback_data: `rpt_${pid}` }]]
      : [
          [{ text: REASONS.ua, callback_data: `fb_ua_${pid}` }],
          [{ text: REASONS.vg, callback_data: `fb_vg_${pid}` }],
          [{ text: REASONS.sp, callback_data: `fb_sp_${pid}` }],
          [{ text: REASONS.rp, callback_data: `fb_rp_${pid}` }],
          [{ text: "Back", callback_data: `rptb_${pid}` }],
        ];
    return tg(env, "editMessageReplyMarkup", { chat_id: chatId, message_id: mid, reply_markup: { inline_keyboard: [...likeRows, ...rows, ...keep] } });
  }

  // ---- report reason chosen
  if (data.startsWith("fb_")) {
    const [, code, pid] = data.split("_");
    const reported = Number(pid);
    const reason = REASONS[code];
    if (!reason || !reported || reported === userId) return;
    if (await hasRecentReport(env, userId, reported)) return edit("You have already reported this user today. Thank you.");
    if (code === "ua") {
      await setState(env, userId, "ua", JSON.stringify({ target: reported, stage: "text" }));
      return edit(`Underage report\nPlease describe what happened (at least ${cfg(env, "MIN_REPORT_TEXT")} characters).\nSend /cancel to stop.`);
    }
    const res = await recordReport(env, userId, reported, reason);
    if (res === "dup") return edit("You have already reported this user today. Thank you.");
    if (res === "self") return;
    return edit("✅ Report received. Our team will look into it. Thank you.");
  }

  // ---- media requests (photo / sticker / video / file, har ek ki alag request)
  if (data.startsWith("m_acc_") || data.startsWith("m_dec_")) {
    const [, action, cat, sid] = data.split("_");
    const senderId = Number(sid);
    if (!CAT_NAME[cat] || !senderId) return;
    const partnerOfMe = await getPartner(env, userId);
    const state = await getConsent(env, senderId, userId, cat);
    if (partnerOfMe !== senderId || state !== "pending") {
      return edit("This request is no longer valid.");
    }
    if (action === "acc") {
      await setConsent(env, senderId, userId, cat, "accepted");
      const { results } = await env.DB.prepare("SELECT kind, file_id FROM media_pending WHERE sender_id = ? AND receiver_id = ? AND cat = ? ORDER BY id").bind(senderId, userId, cat).all();
      await env.DB.prepare("DELETE FROM media_pending WHERE sender_id = ? AND receiver_id = ? AND cat = ?").bind(senderId, userId, cat).run();
      await edit(`**Accepted.** ${CAT_PLURAL[cat][0].toUpperCase() + CAT_PLURAL[cat].slice(1)} from your partner will now be delivered in this chat.`, { parse_mode: "Markdown" });
      for (const r of results) await sendMedia(env, userId, r.kind, r.file_id);
      return send(env, senderId, `**Your partner accepted your ${CAT_NAME[cat]} request** ✅`, { parse_mode: "Markdown" });
    }
    await setConsent(env, senderId, userId, cat, "declined");
    await env.DB.prepare("DELETE FROM media_pending WHERE sender_id = ? AND receiver_id = ? AND cat = ?").bind(senderId, userId, cat).run();
    await edit("**You declined the request.**", { parse_mode: "Markdown" });
    return send(env, senderId, `**Your partner declined your ${CAT_NAME[cat]} request.**`, { parse_mode: "Markdown" });
  }

  // ---- save partner (dono ki marzi se)
  if (data.startsWith("sv_acc_") || data.startsWith("sv_dec_")) {
    const rid = Number(data.split("_")[2]);
    const r = await env.DB.prepare("SELECT * FROM saved_requests WHERE id = ?").bind(rid).first();
    if (!r || r.to_id !== userId || r.kind !== "save" || r.status !== "shown" || r.ts < nowSec() - 86400) return edit("This request has expired.");
    if (data.startsWith("sv_dec_")) {
      await env.DB.prepare("UPDATE saved_requests SET status = 'declined' WHERE id = ?").bind(rid).run();
      await edit("You declined the save request.");
      return notify(env, r.from_id, "Your save request was not accepted.", userId);
    }
    if ((await savedCount(env, userId)) >= MAX_SAVED || (await savedCount(env, r.from_id)) >= MAX_SAVED) {
      await env.DB.prepare("UPDATE saved_requests SET status = 'expired' WHERE id = ?").bind(rid).run();
      return edit(`Could not save: a saved list is full (${MAX_SAVED}).`);
    }
    const nameMine = await defaultName(env, userId);
    const nameTheirs = await defaultName(env, r.from_id);
    await env.DB.batch([
      env.DB.prepare("INSERT OR REPLACE INTO saved_partners (user_id, partner_id, nickname) VALUES (?, ?, ?)").bind(userId, r.from_id, nameMine),
      env.DB.prepare("INSERT OR REPLACE INTO saved_partners (user_id, partner_id, nickname) VALUES (?, ?, ?)").bind(r.from_id, userId, nameTheirs),
      env.DB.prepare("UPDATE saved_requests SET status = 'accepted' WHERE id = ?").bind(rid),
    ]);
    await edit(`✅ Saved as ${nameMine}. You can rename it in Saved Partners.`);
    return notify(env, r.from_id, `💾 Your saved partner accepted your request. Saved as ${nameTheirs}.`, userId);
  }

  // ---- connect request (saved list se)
  if (data.startsWith("cn_acc_") || data.startsWith("cn_dec_")) {
    const rid = Number(data.split("_")[2]);
    const r = await env.DB.prepare("SELECT * FROM saved_requests WHERE id = ?").bind(rid).first();
    if (!r || r.to_id !== userId || r.kind !== "connect" || r.status !== "shown" || r.ts < nowSec() - 86400) return edit("This request has expired.");
    if (data.startsWith("cn_dec_")) {
      await env.DB.prepare("UPDATE saved_requests SET status = 'declined' WHERE id = ?").bind(rid).run();
      await edit("You declined the request.");
      return notify(env, r.from_id, "Your connect request was not accepted.", userId);
    }
    if ((await getPartner(env, userId)) || (await getPartner(env, r.from_id))) {
      await env.DB.prepare("UPDATE saved_requests SET status = 'expired' WHERE id = ?").bind(rid).run();
      return edit("This request is no longer available (someone is in another chat).");
    }
    const a = r.from_id;
    const b = userId;
    await env.DB.batch([
      env.DB.prepare("UPDATE saved_requests SET status = 'accepted' WHERE id = ?").bind(rid),
      env.DB.prepare("DELETE FROM queue WHERE user_id IN (?, ?)").bind(a, b),
      env.DB.prepare("INSERT OR REPLACE INTO chats (user_id, partner_id) VALUES (?, ?)").bind(a, b),
      env.DB.prepare("INSERT OR REPLACE INTO chats (user_id, partner_id) VALUES (?, ?)").bind(b, a),
      env.DB.prepare("DELETE FROM recent WHERE user_id IN (?, ?)").bind(a, b),
      env.DB.prepare("UPDATE users SET chat_count = COALESCE(chat_count, 0) + 1 WHERE user_id IN (?, ?)").bind(a, b),
      env.DB.prepare("INSERT INTO daily_stats (day, chats) VALUES (?, 1) ON CONFLICT(day) DO UPDATE SET chats = chats + 1").bind(dayKey(nowSec())),
    ]);
    await edit("✅ Accepted.");
    return announceMatch(env, a, b, "**Connected with your saved partner.** 🔗");
  }

  if (data.startsWith("view_saved_")) {
    const pid = Number(data.split("_")[2]);
    const row = await env.DB.prepare("SELECT nickname FROM saved_partners WHERE user_id = ? AND partner_id = ?").bind(userId, pid).first();
    if (!row) return edit("This partner is no longer in your saved list.");
    const keyboard = {
      inline_keyboard: [
        [{ text: "🔗 Connect", callback_data: `sc_${pid}` }, { text: "✏️ Rename", callback_data: `sr_${pid}` }],
        [{ text: "🗑 Remove", callback_data: `remove_saved_${pid}` }, { text: "🚫 Block", callback_data: `sb_${pid}` }],
      ],
    };
    return edit(`**Saved Partner**\nName: ${row.nickname || "Saved Partner"}\n\nWhat would you like to do?`, { reply_markup: keyboard });
  }

  if (data.startsWith("sc_")) {
    const pid = Number(data.split("_")[1]);
    if (!(await isSaved(env, userId, pid))) return edit("This partner is no longer in your saved list.");
    if (await getPartner(env, userId)) return edit("End your current chat first, then tap Connect.");
    if ((await isBlocked(env, pid, userId)) || (await isBlocked(env, userId, pid))) return edit("The request could not be sent.");
    if (await requestedToday(env, userId, pid)) return edit("You already sent a request to this partner today.");
    const busy = !!(await getPartner(env, pid));
    const r = await env.DB.prepare("INSERT INTO saved_requests (from_id, to_id, kind, ts, status) VALUES (?, ?, 'connect', ?, ?) RETURNING id").bind(userId, pid, nowSec(), busy ? "pending" : "shown").first();
    if (!busy) await send(env, pid, "🔗 Your saved partner wants to chat with you. Accept?", { reply_markup: reqKb("cn", r.id) });
    return edit("🔗 Request sent. They will see it and can accept or decline.");
  }

  if (data.startsWith("sr_")) {
    const pid = Number(data.split("_")[1]);
    await setState(env, userId, "rename", String(pid));
    return edit("✏️ Send a new nickname (up to 20 characters). Send /cancel to stop.");
  }

  if (data.startsWith("sb_")) {
    const pid = Number(data.split("_")[1]);
    await env.DB.batch([
      env.DB.prepare("DELETE FROM saved_partners WHERE (user_id = ? AND partner_id = ?) OR (user_id = ? AND partner_id = ?)").bind(userId, pid, pid, userId),
      env.DB.prepare("INSERT OR IGNORE INTO blocks (user_id, blocked_id) VALUES (?, ?)").bind(userId, pid),
    ]);
    return edit("🚫 Blocked and removed. You will not be matched with this person again.");
  }

  if (data.startsWith("remove_saved_")) {
    const pid = Number(data.split("_")[2]);
    await env.DB.prepare("DELETE FROM saved_partners WHERE user_id = ? AND partner_id = ?").bind(userId, pid).run();
    return edit("🗑 Partner removed from your saved list.");
  }
}

// ---------------------------------------------------------------- Entry points

async function handleUpdate(env, update) {
  const t0 = Date.now();
  try {
    await ensureSchema(env);
    await loadStaff(env);
    if (update.message) return await onMessage(env, update.message);
    if (update.callback_query) return await onCallback(env, update.callback_query);
    if (update.chat_member) return await onChatMember(env, update.chat_member);
  } finally {
    await flushInactive(env);
    const ms = Date.now() - t0;
    if (ms > 1500) {
      const what = update.callback_query ? "cb:" + String(update.callback_query.data || "").slice(0, 20) : "msg:" + String((update.message && update.message.text) || "(media)").slice(0, 20);
      console.log("slow update", ms + "ms", what);
    }
  }
}

// ---------------------------------------------------------------- Reminders (sust users ko yaad dilana)
// Pehla reminder 3 din baad, doosra 7 din, teesra 14 din, uske baad har 7 din. User wapas aaye to ginti 0.
const REMIND_MAX = 10;      // ek user ko lagatar max itne reminder (wapas aane par phir se shuru)
const REMIND_BATCH = 20;    // har minute max itne users (free plan ki limit ke andar)
const REMIND_FROM_HOUR = 9, REMIND_TO_HOUR = 21; // sirf din me (IST), raat ko nahi
function remindAfterDays(n) { return n === 0 ? 3 : n === 1 ? 7 : n === 2 ? 14 : 14 + 7 * (n - 2); }
const REMIND_TEXT = [
  "👋 Hey! It's been a few days. Someone new might be waiting to chat. Tap /search to find a partner.",
  "💬 We miss you on Nexus! Come back and meet someone new. Tap /search to start.",
  "🌍 New people join Nexus every day. Check /profile for your badges and streak, then tap /search to chat.",
  "👋 We're still here whenever you feel like chatting. Tap /search to meet someone new.",
];
async function runReminders(env) {
  const st = await getSettings(env);
  if (st.remind_on !== "1") return;
  const t = nowSec();
  const hour = new Date((t + IST_OFFSET) * 1000).getUTCHours();
  if (hour < REMIND_FROM_HOUR || hour >= REMIND_TO_HOUR) return;
  const { results } = await env.DB.prepare(
    `SELECT user_id, COALESCE(remind_count, 0) AS n FROM users
     WHERE banned = 0 AND COALESCE(inactive, 0) = 0 AND last_seen IS NOT NULL
       AND gender IS NOT NULL AND age IS NOT NULL AND language IS NOT NULL
       AND COALESCE(remind_count, 0) < ?1
       AND ?2 - last_seen >= (CASE COALESCE(remind_count, 0) WHEN 0 THEN 3 WHEN 1 THEN 7 WHEN 2 THEN 14 ELSE 14 + 7 * (remind_count - 2) END) * 86400
       AND (COALESCE(remind_count, 0) = 0 OR last_remind IS NULL OR ?2 - last_remind >= (CASE remind_count WHEN 1 THEN 4 ELSE 7 END) * 86400)
       AND user_id NOT IN (SELECT user_id FROM chats)
       AND user_id NOT IN (SELECT user_id FROM queue)
     ORDER BY last_seen ASC LIMIT ?3`
  ).bind(REMIND_MAX, t, REMIND_BATCH).all();
  if (!results.length) return;
  const upd = [];
  for (let i = 0; i < results.length; i += 10) {
    await Promise.all(results.slice(i, i + 10).map(async (u) => {
      const r = await tg(env, "sendMessage", { chat_id: u.user_id, text: REMIND_TEXT[Math.min(u.n, REMIND_TEXT.length - 1)] });
      // bheja ya fail hua (blocked/deleted), dono me ginti badhao taaki dobara na chune
      upd.push(env.DB.prepare("UPDATE users SET remind_count = COALESCE(remind_count, 0) + 1, last_remind = ? WHERE user_id = ?").bind(t, u.user_id));
    }));
  }
  if (upd.length) await env.DB.batch(upd);
  await flushInactive(env);
}

async function runCron(env) {
  await ensureSchema(env);
  await processBroadcast(env);
  await expireBans(env);
  await expireRestrictions(env);
  await sweepGames(env);
  await sweepRequests(env);
  await runMatcher(env);
  try { await sweepStaleChats(env, { limit: 5 }); } catch (e) { console.log('stale chats error', String(e)); }
  await runReminders(env);
}

export default {
  async fetch(request, env0, ctx) {
    const env = env0;
    const url = new URL(request.url);
    try {
      if (request.method === "POST" && env.BOT_TOKEN && url.pathname === `/webhook/${env.BOT_TOKEN}`) {
        const update = await request.json();
        env.__wait = (p) => ctx.waitUntil(p.catch((e) => console.log("timer error", String(e))));
        // Telegram ko turant OK, kaam background mein
        ctx.waitUntil(handleUpdate(env, update).catch((e) => console.log("update error", (e && e.stack) || String(e))));
        return new Response("OK");
      }

      // AdsGram "Reward URL": user ad ka reward button dabata hai to AdsGram yahan call karta hai. Hum koi inaam nahi dete, bas OK jawab dete hain.
      if (url.pathname === "/adsgram-reward") return new Response("OK");

      if (url.pathname === "/setup") {
        if (!env.BOT_TOKEN) return new Response("BOT_TOKEN secret nahi mila. Settings > Variables and Secrets mein add karo.", { status: 500 });
        if (!env.DB) return new Response("DB binding nahi mili. Settings > Bindings mein D1 database add karo, variable name DB.", { status: 500 });
        await ensureSchema(env);
        const webhookUrl = `${url.origin}/webhook/${env.BOT_TOKEN}`;
        const r = await tg(env, "setWebhook", { url: webhookUrl, allowed_updates: ["message", "callback_query", "chat_member"] });
        await tg(env, "setMyCommands", { commands: MENU_OUT });
        const admins = adminIds(env).length;
        return new Response(
          r.ok
            ? `Done! Webhook set ho gaya.\nAdmins configured: ${admins}${admins ? "" : " (ADMIN_IDS variable add karo, apna ID bot ke /myid se milega)"}\nAb Telegram mein bot ko /start bhejo.`
            : "Webhook set nahi hua: " + JSON.stringify(r),
          { status: r.ok ? 200 : 500 }
        );
      }

      return new Response(`Bot is running via Webhook!\nBOT_TOKEN: ${env.BOT_TOKEN ? "ok" : "MISSING"}\nDB: ${env.DB ? "ok" : "MISSING"}\nVersion: ${CODE_VERSION}`);
    } catch (e) {
      console.log("fetch error", (e && e.stack) || String(e));
      return new Response("Error", { status: 500 });
    }
  },

  async scheduled(event, env, ctx) {
    ctx.waitUntil(runCron(env).catch((e) => console.log("cron error", (e && e.stack) || String(e))));
  },
};
