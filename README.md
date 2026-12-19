
# ============================================================
# 🐓 QOQOLI POQOLI BOT 3.3
# BALE BOT | PYDROID 3
# GROUP FUNNY MODE + PRIVATE FORMAL MODE
# MARKET + COINS + CUSTOMIZATION + GIFTS + ADMIN PANEL
# ============================================================

import requests
import time
import json
import os
import random
import string
from datetime import date

# ================= CONFIG =================

TOKEN = "584217604:CEfLPaR9Xe440MFIEgxFOFj99s0Lp5Aufjk"

ADMIN_PASSWORD = "2626"

API = f"https://tapi.bale.ai/bot{TOKEN}"

DB_FILE = "qoqoli_data.json"

POLL_TIMEOUT = 30

# ================= DATABASE =================

def default_data():
    return {
        "users": {},
        "chats": [],
        "products": {
            "کلاه پادشاهی": {
                "price": 100,
                "type": "hat"
            },
            "عینک خفن": {
                "price": 150,
                "type": "glasses"
            },
            "تاج طلایی": {
                "price": 300,
                "type": "crown"
            },
            "لباس سلطنتی": {
                "price": 250,
                "type": "clothes"
            }
        },
        "gift_codes": {},
        "enabled": True,
        "total_messages": 0
    }


def load_data():
    if os.path.exists(DB_FILE):
        try:
            with open(DB_FILE, "r", encoding="utf-8") as f:
                data = json.load(f)

            default = default_data()

            for key, value in default.items():
                if key not in data:
                    data[key] = value

            return data

        except Exception:
            pass

    return default_data()


data = load_data()


def save_data():
    try:
        with open(DB_FILE, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=4)
    except Exception as e:
        print("Database Error:", e)


# ================= BALE API =================

def api(method, payload=None):
    try:
        response = requests.post(
            f"{API}/{method}",
            json=payload or {},
            timeout=40
        )

        result = response.json()

        if not result.get("ok"):
            print("API ERROR:", result)

        return result

    except Exception as e:
        print("CONNECTION ERROR:", e)
        return {"ok": False}


def send(chat_id, text, keyboard=None):
    payload = {
        "chat_id": chat_id,
        "text": str(text)
    }

    if keyboard:
        payload["reply_markup"] = keyboard

    return api("sendMessage", payload)


def send_photo(chat_id, photo, caption=""):
    return api("sendPhoto", {
        "chat_id": chat_id,
        "photo": photo,
        "caption": caption
    })


# ================= KEYBOARDS =================

OLD_MENU = [
    "😂 واکنش‌های خنده‌دار",
    "🐔 اخبار خروسان",
    "🤣 جوک و لطیفه",
    "🥔 اسم‌ساز مسخره",
    "🤪 چرت‌وپرت‌ساز",
    "👨‍⚖️ دادگاه خروسان",
    "🔮 فال الکی",
    "🚨 خبر فوری الکی",
    "🥚 اعترافات تخم‌مرغی",
    "👑 فرمان پادشاه خروس‌ها",
    "🧠 مغز تعطیل",
    "👽 پیام فضایی",
    "🍕 رستوران عجیب",
    "🏫 مدرسه خروسان",
    "🎤 رادیو قوقولی",
    "💬 دیالوگ خنده‌دار",
    "🐸 مسابقه مسخره",
    "📢 آگهی خنده‌دار",
    "🧑‍🍳 آشپزی عجیب",
    "🎲 جمله تصادفی"
]

PRIVATE_MENU = {
    "keyboard": [
        ["🏪 بازار قوقولی", "🎨 شخصی‌سازی"],
        ["🪙 موجودی سکه", "🎁 کد هدیه"],
        ["📅 جایزه روزانه", "👤 حساب کاربری"],
        ["👑 پنل مدیریت"],
        ["ℹ️ راهنمای ربات"]
    ],
    "resize_keyboard": True
}


def group_menu():
    rows = []

    for i in range(0, len(OLD_MENU), 2):
        rows.append(OLD_MENU[i:i + 2])

    rows.extend([
        ["🏪 بازار قوقولی", "🎨 شخصی‌سازی"],
        ["🪙 موجودی سکه", "🎁 کد هدیه"],
        ["📅 جایزه روزانه", "👤 حساب کاربری"],
        ["👑 پنل مدیریت"],
        ["ℹ️ راهنمای ربات"]
    ])

    return {
        "keyboard": rows,
        "resize_keyboard": True
    }


def back_menu(is_group):
    if is_group:
        return group_menu()
    return PRIVATE_MENU


def admin_menu():
    return {
        "keyboard": [
            ["📊 آمار ربات", "🎁 ساخت کد هدیه"],
            ["💰 شارژ سکه", "➖ کسر سکه"],
            ["➕ افزودن محصول", "❌ حذف محصول"],
            ["📢 پیام همگانی"],
            ["🔴 خاموش کردن", "🟢 روشن کردن"],
            ["🚪 خروج از مدیریت"]
        ],
        "resize_keyboard": True
    }


def cancel_menu(is_group):
    return {
        "keyboard": [
            ["❌ لغو عملیات"]
        ],
        "resize_keyboard": True
    }


# ================= USERS =================

def get_user(uid, name="کاربر"):
    uid = str(uid)

    if uid not in data["users"]:
        data["users"][uid] = {
            "name": name,
            "coins": 100,
            "score": 0,
            "items": [],
            "equipped": [],
            "daily": "",
            "gift_used": [],
            "messages": 0
        }

    user = data["users"][uid]

    user.setdefault("name", name)
    user.setdefault("coins", 100)
    user.setdefault("score", 0)
    user.setdefault("items", [])
    user.setdefault("equipped", [])
    user.setdefault("daily", "")
    user.setdefault("gift_used", [])
    user.setdefault("messages", 0)

    user["name"] = name or user["name"]

    return user


def add_coins(uid, amount):
    user = get_user(uid)
    user["coins"] += int(amount)
    save_data()


# ================= GROUP / PRIVATE =================

def is_group_chat(message):
    chat_type = message.get("chat", {}).get("type", "")
    return chat_type in ("group", "supergroup")


def remember_chat(chat_id):
    chat_id = str(chat_id)

    if chat_id not in data["chats"]:
        data["chats"].append(chat_id)
        save_data()


# ================= FUNNY CONTENT =================

CATEGORIES = {

    "😂 واکنش‌های خنده‌دار": [
        "یکی به من گفت آروم باش؛ منم وایسادم! 😂",
        "این اتفاق باید در تاریخ خروسان ثبت بشه!",
        "مغز من الان در حالت ذخیره انرژی است!"
    ],

    "🐔 اخبار خروسان": [
        "خبر فوری: یک خروس امروز دیر از خواب بیدار شد!",
        "گزارش شده تخم‌مرغ‌ها جلسه اضطراری برگزار کردند!",
        "امروز قیمت دانه در بازار خروسان افزایش یافت!"
    ],

    "🤣 جوک و لطیفه": [
        "به خروس گفتند چرا صبح زود بیدار می‌شی؟ گفت چون ساعت زنگ می‌زنه!",
        "تخم‌مرغ رفت دکتر؛ گفت احساس پوچی دارم!",
        "خروس رفت مدرسه، معلم گفت صدات رو بیار پایین!"
    ],

    "🥔 اسم‌ساز مسخره": [
        "جناب سیب‌زمینی سوم",
        "شاه خیارستان",
        "قوقولی اعظم",
        "پادشاه دمپایی‌ها"
    ],

    "🤪 چرت‌وپرت‌ساز": [
        "امروز یک ابر با دمپایی از آسمان رد شد!",
        "خیارها تصمیم گرفتند فضانورد شوند!",
        "مغز خروس به مرخصی استعلاجی رفت!"
    ],

    "👨‍⚖️ دادگاه خروسان": [
        "متهم به جرم نخوردن دانه محکوم شد!",
        "دادگاه اعلام کرد خیار بی‌گناه است!",
        "قاضی گفت جلسه بعدی با حضور تخم‌مرغ برگزار می‌شود!"
    ],

    "🔮 فال الکی": [
        "امروز یک اتفاق عجیب در انتظار دمپایی توست!",
        "ستاره‌ها می‌گویند امروز روز خوش‌شانسی خروس‌هاست!",
        "فال تو می‌گوید یک دانه خوشمزه در راه است!"
    ],

    "🚨 خبر فوری الکی": [
        "خبر فوری: یک خروس کنترل تلویزیون را گم کرد!",
        "تمام خیارهای شهر در حال اعتصاب هستند!",
        "یک سیب‌زمینی به مقام وزارت رسید!"
    ],

    "🥚 اعترافات تخم‌مرغی": [
        "من همیشه می‌خواستم نیمرو بشم!",
        "من از ماهیتابه می‌ترسم!",
        "یک بار نزدیک بود املت بشم!"
    ],

    "👑 فرمان پادشاه خروس‌ها": [
        "از امروز همه باید با قوقولی سلام کنند!",
        "فرمان سلطنتی: دانه‌ها رایگان شوند!",
        "تمام خیارها باید تاج بگذارند!"
    ],

    "🧠 مغز تعطیل": [
        "لطفاً بعداً مراجعه کنید؛ مغز در حال استراحته!",
        "مغز شما به سرور خروسستان متصل شد!",
        "درخواست شما در صف انتظار سیب‌زمینی قرار گرفت!"
    ],

    "👽 پیام فضایی": [
        "بیپ بیپ! سیاره خروس‌ها آماده است!",
        "پیام دریافت شد؛ لطفاً دانه ارسال کنید!",
        "موجودات فضایی به دنبال خروس گمشده هستند!"
    ],

    "🍕 رستوران عجیب": [
        "امروز پیتزای تخم‌مرغی ویژه داریم!",
        "منوی امروز: خوراک خیار با سس قوقولی!",
        "آشپزخانه به دلیل فرار سیب‌زمینی تعطیل است!"
    ],

    "🏫 مدرسه خروسان": [
        "امتحان امروز: سه بار قوقولی کن!",
        "مدیر مدرسه اعلام کرد زنگ تفریح تمدید شد!",
        "دانش‌آموزان باید یک دانه به مدرسه بیاورند!"
    ],

    "🎤 رادیو قوقولی": [
        "شنوندگان عزیز، به رادیو قوقولی خوش آمدید!",
        "برنامه امروز: آموزش قوقولی حرفه‌ای!",
        "موسیقی امروز مخصوص خروس‌های خوش‌صداست!"
    ],

    "💬 دیالوگ خنده‌دار": [
        "خروس: کجایی؟ تخم‌مرغ: توی یخچالم!",
        "خیار: من سبزم! سیب‌زمینی: به من چه!",
        "قوقولی: سلام! دمپایی: خداحافظ!"
    ],

    "🐸 مسابقه مسخره": [
        "مسابقه امروز: چه کسی بلندتر قوقولی می‌کند؟",
        "برنده مسابقه خیار طلایی دریافت می‌کند!",
        "شرکت‌کنندگان آماده پرش سیب‌زمینی باشند!"
    ],

    "📢 آگهی خنده‌دار": [
        "یک عدد دمپایی گم شده؛ یابنده جایزه می‌گیرد!",
        "به یک خروس با صدای بلند نیازمندیم!",
        "فروش ویژه خیارهای فضایی آغاز شد!"
    ],

    "🧑‍🍳 آشپزی عجیب": [
        "مواد لازم: دو خیار، یک تخم‌مرغ و کمی قوقولی!",
        "امروز قرار است سوپ سیب‌زمینی فضایی درست کنیم!",
        "آشپز گفت نمک نداریم؛ از دانه استفاده کنید!"
    ],

    "🎲 جمله تصادفی": [
        "زندگی کوتاه است؛ قوقولی بلند بزن!",
        "هر دانه یک امید تازه است!",
        "هیچ خروسی بدون رؤیا به پادشاهی نمی‌رسد!"
    ]
}


REACTIONS = {
    "سلام": [
        "سلام! قوقولی قوقو! 😂",
        "سلام به رئیس خروسان!",
        "درود بر پادشاه گروه!"
    ],
    "خوبی": [
        "خوبم، فقط دانه کم دارم!",
        "عالی‌ام؛ مغزم هنوز روشنه!",
        "خوبم، خروسستان امنه!"
    ],
    "چرا": [
        "چون خروس این‌طوری تصمیم گرفته!",
        "سؤال سختیه؛ باید از خیار بپرسم!",
        "چون قانون قوقولی همینه!"
    ],
    "بیا": [
        "اومدم؛ با یک کیسه دانه!",
        "در راه هستم؛ دمپایی‌هامو پیدا کنم!",
        "قوقولی! رسیدم!"
    ],
    "😂": [
        "خنده‌ات به گوش تمام خروس‌ها رسید!",
        "این خنده در تاریخ ثبت شد!",
        "قوقولی از شدت خنده!"
    ],
    "🤣": [
        "دیگه خروس‌ها هم دارن می‌خندن!",
        "لطفاً آرام‌تر؛ تخم‌مرغ‌ها می‌ترسن!",
        "خنده تأیید شد!"
    ]
}


def random_reply(items):
    return random.choice(items)


# ================= MARKET =================

def market(chat_id, is_group):
    products = data["products"]

    text = "🏪 بازار قوقولی\n\n"

    if not products:
        text += "فعلاً محصولی موجود نیست."
    else:
        for name, info in products.items():
            text += (
                f"🛍 {name}\n"
                f"💰 قیمت: {info['price']} سکه\n\n"
            )

    text += "برای خرید، نام محصول را ارسال کن."

    send(chat_id, text, back_menu(is_group))


def buy_product(chat_id, uid, name, is_group):
    products = data["products"]
    user = get_user(uid)

    if name not in products:
        send(
            chat_id,
            "این محصول در بازار وجود ندارد.",
            back_menu(is_group)
        )
        return

    product = products[name]
    price = int(product["price"])

    if name in user["items"]:
        send(
            chat_id,
            "این محصول را قبلاً خریداری کرده‌ای.",
            back_menu(is_group)
        )
        return

    if user["coins"] < price:
        send(
            chat_id,
            "سکه کافی نداری.",
            back_menu(is_group)
        )
        return

    user["coins"] -= price
    user["items"].append(name)

    save_data()

    send(
        chat_id,
        f"خرید موفق بود!\n\n"
        f"محصول: {name}\n"
        f"هزینه: {price} سکه\n"
        f"موجودی جدید: {user['coins']} سکه",
        back_menu(is_group)
    )


# ================= CUSTOMIZATION =================

def customization(chat_id, uid, is_group):
    user = get_user(uid)

    text = "🎨 شخصی‌سازی خروس\n\n"

    if not user["items"]:
        text += "هنوز آیتمی خریداری نکرده‌ای."
    else:
        for item in user["items"]:
            status = "✅ فعال" if item in user["equipped"] else "▫️ خریداری شده"
            text += f"• {item} - {status}\n"

        text += "\nبرای فعال‌کردن، نام آیتم را ارسال کن."

    send(chat_id, text, back_menu(is_group))


def equip_item(chat_id, uid, name, is_group):
    user = get_user(uid)

    if name not in user["items"]:
        send(
            chat_id,
            "این آیتم را خریداری نکرده‌ای.",
            back_menu(is_group)
        )
        return

    if name in user["equipped"]:
        user["equipped"].remove(name)
        result = "آیتم غیرفعال شد."
    else:
        user["equipped"].append(name)
        result = "آیتم با موفقیت فعال شد!"

    save_data()

    send(chat_id, result, back_menu(is_group))


# ================= DAILY REWARD =================

def daily_reward(chat_id, uid, is_group):
    user = get_user(uid)
    today = str(date.today())

    if user["daily"] == today:
        send(
            chat_id,
            "جایزه امروز را قبلاً دریافت کرده‌ای.",
            back_menu(is_group)
        )
        return

    reward = 50
    user["coins"] += reward
    user["daily"] = today

    save_data()

    send(
        chat_id,
        f"🎁 جایزه روزانه دریافت شد!\n\n"
        f"💰 {reward} سکه به حسابت اضافه شد.\n"
        f"موجودی: {user['coins']} سکه",
        back_menu(is_group)
    )


# ================= GIFT CODE =================

def use_gift(chat_id, uid, code, is_group):
    code = code.strip().upper()

    if code not in data["gift_codes"]:
        send(
            chat_id,
            "کد هدیه معتبر نیست.",
            back_menu(is_group)
        )
        return

    user = get_user(uid)

    if code in user["gift_used"]:
        send(
            chat_id,
            "این کد را قبلاً استفاده کرده‌ای.",
            back_menu(is_group)
        )
        return

    reward = int(data["gift_codes"][code])

    user["coins"] += reward
    user["gift_used"].append(code)

    save_data()

    send(
        chat_id,
        f"🎉 کد هدیه پذیرفته شد!\n"
        f"💰 {reward} سکه دریافت کردی.",
        back_menu(is_group)
    )


# ================= PROFILE =================

def profile(chat_id, uid, is_group):
    user = get_user(uid)

    text = (
        "👤 حساب کاربری\n\n"
        f"نام: {user['name']}\n"
        f"شناسه: {uid}\n"
        f"🪙 سکه: {user['coins']}\n"
        f"⭐ امتیاز: {user['score']}\n"
        f"🛍 تعداد آیتم‌ها: {len(user['items'])}\n"
        f"💬 تعداد پیام‌ها: {user['messages']}"
    )

    send(chat_id, text, back_menu(is_group))


# ================= ADMIN SYSTEM =================

admin_sessions = {}
admin_states = {}


def is_admin_logged_in(uid):
    return str(uid) in admin_sessions


def admin_panel(chat_id, uid):
    uid = str(uid)

    if is_admin_logged_in(uid):
        send(
            chat_id,
            "👑 به پنل مدیریت خوش آمدید.",
            admin_menu()
        )
        return

    admin_states[uid] = "password"

    send(
        chat_id,
        "🔐 رمز عبور خود را وارد کنید:",
        cancel_menu(False)
    )


def admin_statistics():
    return (
        "📊 آمار کلی ربات\n\n"
        f"👥 کاربران: {len(data['users'])}\n"
        f"💬 چت‌های ثبت‌شده: {len(data['chats'])}\n"
        f"🛍 محصولات: {len(data['products'])}\n"
        f"🎁 کدهای هدیه: {len(data['gift_codes'])}\n"
        f"📨 پیام‌ها: {data['total_messages']}\n"
        f"⚙️ وضعیت: {'فعال' if data['enabled'] else 'خاموش'}"
    )


def generate_gift_code():
    return "QOQOLI-" + "".join(
        random.choices(string.ascii_uppercase + string.digits, k=6)
    )


def admin_command(chat_id, uid, txt):
    uid = str(uid)

    if not is_admin_logged_in(uid):
        send(chat_id, "ابتدا وارد پنل مدیریت شوید.")
        return True

    if txt == "📊 آمار ربات":
        send(chat_id, admin_statistics(), admin_menu())
        return True

    if txt == "🎁 ساخت کد هدیه":
        admin_states[uid] = "gift_amount"
        send(chat_id, "مقدار سکه کد هدیه را وارد کنید:")
        return True

    if txt == "💰 شارژ سکه":
        admin_states[uid] = "charge"
        send(chat_id, "شناسه کاربر و مقدار سکه را با فاصله بفرستید:\nمثال:\n123456 500")
        return True

    if txt == "➖ کسر سکه":
        admin_states[uid] = "remove_coins"
        send(chat_id, "شناسه کاربر و مقدار سکه را با فاصله بفرستید:")
        return True

    if txt == "➕ افزودن محصول":
        admin_states[uid] = "add_product"
        send(chat_id, "نام محصول و قیمت را با فاصله بفرستید:\nمثال:\nکلاه 200")
        return True

    if txt == "❌ حذف محصول":
        admin_states[uid] = "remove_product"
        send(chat_id, "نام محصول موردنظر را بفرستید:")
        return True

    if txt == "📢 پیام همگانی":
        admin_states[uid] = "broadcast"
        send(chat_id, "متن پیام همگانی را ارسال کنید:")
        return True

    if txt == "🔴 خاموش کردن":
        data["enabled"] = False
        save_data()
        send(chat_id, "ربات خاموش شد.", admin_menu())
        return True

    if txt == "🟢 روشن کردن":
        data["enabled"] = True
        save_data()
        send(chat_id, "ربات روشن شد.", admin_menu())
        return True

    if txt == "🚪 خروج از مدیریت":
        admin_sessions.pop(uid, None)
        admin_states.pop(uid, None)
        send(chat_id, "از پنل مدیریت خارج شدید.", PRIVATE_MENU)
        return True

    return False


def process_admin_state(chat_id, uid, txt, is_group):
    uid = str(uid)

    if uid not in admin_states:
        return False

    state = admin_states[uid]

    if txt == "❌ لغو عملیات":
        admin_states.pop(uid, None)
        send(chat_id, "عملیات لغو شد.", admin_menu())
        return True

    if state == "password":
        admin_states.pop(uid, None)

        if txt == ADMIN_PASSWORD and ADMIN_PASSWORD != "رمز_قوی_خودت_را_اینجا_قرار_بده":
            admin_sessions[uid] = True
            send(
                chat_id,
                "رمز عبور درست بود، شما وارد شدید.",
                admin_menu()
            )
        else:
            send(
                chat_id,
                "رمز عبور اشتباه بود.",
                back_menu(is_group)
            )

        return True

    if not is_admin_logged_in(uid):
        admin_states.pop(uid, None)
        send(chat_id, "دسترسی مدیریت ندارید.")
        return True

    if state == "gift_amount":
        try:
            amount = int(txt)

            if amount <= 0:
                raise ValueError

            code = generate_gift_code()
            data["gift_codes"][code] = amount

            save_data()

            admin_states.pop(uid, None)

            send(
                chat_id,
                f"کد هدیه ساخته شد!\n\n"
                f"کد: {code}\n"
                f"جایزه: {amount} سکه",
                admin_menu()
            )

        except ValueError:
            send(chat_id, "لطفاً یک عدد معتبر وارد کنید.")

        return True

    if state in ("charge", "remove_coins"):
        try:
            parts = txt.split()

            if len(parts) != 2:
                raise ValueError

            target = str(parts[0])
            amount = int(parts[1])

            if amount <= 0:
                raise ValueError

            if target not in data["users"]:
                send(chat_id, "کاربر پیدا نشد.")
                return True

            user = get_user(target)

            if state == "charge":
                user["coins"] += amount
                result = "سکه‌ها با موفقیت شارژ شدند."
            else:
                user["coins"] = max(0, user["coins"] - amount)
                result = "سکه‌ها با موفقیت کسر شدند."

            admin_states.pop(uid, None)
            save_data()

            send(chat_id, result, admin_menu())

        except ValueError:
            send(chat_id, "اطلاعات نامعتبر است. دوباره ارسال کنید.")

        return True

    if state == "add_product":
        try:
            parts = txt.rsplit(" ", 1)

            if len(parts) != 2:
                raise ValueError

            name = parts[0].strip()
            price = int(parts[1])

            if not name or price <= 0:
                raise ValueError

            data["products"][name] = {
                "price": price,
                "type": "custom"
            }

            admin_states.pop(uid, None)
            save_data()

            send(chat_id, "محصول با موفقیت اضافه شد.", admin_menu())

        except ValueError:
            send(chat_id, "فرمت صحیح نیست. مثال: کلاه 200")

        return True

    if state == "remove_product":
        if txt in data["products"]:
            del data["products"][txt]
            save_data()
            send(chat_id, "محصول حذف شد.", admin_menu())
            admin_states.pop(uid, None)
        else:
            send(chat_id, "محصول پیدا نشد.")

        return True

    if state == "broadcast":
        admin_states.pop(uid, None)

        sent = 0

        for target in list(data["chats"]):
            result = send(target, txt)

            if result.get("ok"):
                sent += 1

            time.sleep(0.05)

        send(
            chat_id,
            f"پیام همگانی ارسال شد.\nتعداد ارسال موفق: {sent}",
            admin_menu()
        )

        return True

    return False


# ================= HELP =================

def help_text(is_group):
    if is_group:
        return (
            "🐓 راهنمای قوقولی پوقولی\n\n"
            "در گروه‌ها می‌توانی از بخش‌های سرگرمی استفاده کنی.\n"
            "۲۰ بخش مختلف خنده‌دار در منوی گروه وجود دارد.\n\n"
            "امکانات دیگر:\n"
            "🏪 بازار\n"
            "🪙 سکه\n"
            "🎨 شخصی‌سازی\n"
            "🎁 کد هدیه\n"
            "📅 جایزه روزانه\n"
            "👤 حساب کاربری"
        )

    return (
        "راهنمای ربات قوقولی پوقولی\n\n"
        "امکانات خصوصی ربات:\n"
        "بازار، خرید محصولات، کیف پول، شخصی‌سازی، "
        "کد هدیه، جایزه روزانه و حساب کاربری.\n\n"
        "بخش سرگرمی فقط در گروه‌ها فعال است."
    )


# ================= MESSAGE HANDLER =================

def handle_message(message):
    if not message:
        return

    chat = message.get("chat", {})
    sender = message.get("from", {})

    if not chat or not sender:
        return

    chat_id = chat.get("id")
    uid = sender.get("id")

    if chat_id is None or uid is None:
        return

    uid = str(uid)
    chat_id = str(chat_id)

    txt = message.get("text", "").strip()

    if not txt:
        return

    is_group = is_group_chat(message)

    name = sender.get("first_name", "کاربر")

    user = get_user(uid, name)

    remember_chat(chat_id)

    user["messages"] += 1
    data["total_messages"] += 1

    save_data()

    # ---------------- START ----------------

    if txt == "/start":
        if is_group:
            send(
                chat_id,
                "🐓 قوقولی پوقولی فعال شد!\n"
                "برای شروع از منوی گروه استفاده کن.",
                group_menu()
            )
        else:
            send(
                chat_id,
                "سلام! به ربات قوقولی پوقولی خوش آمدید.\n"
                "لطفاً از منوی زیر استفاده کنید.",
                PRIVATE_MENU
            )

        return

    # ---------------- STOP CHECK ----------------

    if not data["enabled"] and not is_admin_logged_in(uid):
        send(chat_id, "ربات در حال حاضر غیرفعال است.")
        return

    # ---------------- CANCEL ----------------

    if txt == "❌ لغو عملیات":
        admin_states.pop(uid, None)
        send(chat_id, "عملیات لغو شد.", back_menu(is_group))
        return

    # ---------------- ADMIN PASSWORD ----------------

    if uid in admin_states:
        process_admin_state(chat_id, uid, txt, is_group)
        return

    # ---------------- ADMIN PANEL ----------------

    if txt == "👑 پنل مدیریت":
        admin_panel(chat_id, uid)
        return

    # ---------------- ADMIN COMMANDS ----------------

    if is_admin_logged_in(uid):
        if admin_command(chat_id, uid, txt):
            return

    # ---------------- ENTERTAINMENT GROUP ONLY ----------------

    if txt in OLD_MENU:

        if not is_group:
            send(
                chat_id,
                "این بخش سرگرمی فقط در گروه‌ها فعال است.",
                PRIVATE_MENU
            )
            return

        if txt in CATEGORIES:
            send(
                chat_id,
                random_reply(CATEGORIES[txt]),
                group_menu()
            )
            return

    # ---------------- REACTIONS GROUP ONLY ----------------

    if is_group:
        for key, replies in REACTIONS.items():
            if txt.lower() == key.lower():
                send(chat_id, random_reply(replies), group_menu())
                return

    # ---------------- MARKET ----------------

    if txt == "🏪 بازار قوقولی":
        market(chat_id, is_group)
        return

    # ---------------- COINS ----------------

    if txt == "🪙 موجودی سکه":
        send(
            chat_id,
            f"🪙 موجودی شما: {user['coins']} سکه",
            back_menu(is_group)
        )
        return

    # ---------------- CUSTOMIZATION ----------------

    if txt == "🎨 شخصی‌سازی":
        customization(chat_id, uid, is_group)
        return

    # ---------------- DAILY ----------------

    if txt == "📅 جایزه روزانه":
        daily_reward(chat_id, uid, is_group)
        return

    # ---------------- PROFILE ----------------

    if txt == "👤 حساب کاربری":
        profile(chat_id, uid, is_group)
        return

    # ---------------- GIFT ----------------

    if txt == "🎁 کد هدیه":
        send(
            chat_id,
            "لطفاً کد هدیه خود را ارسال کنید:",
            back_menu(is_group)
        )
        gift_waiting[uid] = True
        return

    if gift_waiting.get(uid):
        gift_waiting.pop(uid, None)
        use_gift(chat_id, uid, txt, is_group)
        return

    # ---------------- GUIDE ----------------

    if txt == "ℹ️ راهنمای ربات":
        send(chat_id, help_text(is_group), back_menu(is_group))
        return

    # ---------------- PRODUCT BUY ----------------

    if txt in data["products"]:
        buy_product(chat_id, uid, txt, is_group)
        return

    # ---------------- EQUIP ITEM ----------------

    if txt in user["items"]:
        equip_item(chat_id, uid, txt, is_group)
        return

    # ---------------- UNKNOWN MESSAGE ----------------

    if is_group:
        unknown = [
            "چی گفتی؟! مغزم رفت دنبال مترجم خروسستان! 😂",
            "من فقط زبان خیار و خروس رو بلدم! 🤣",
            "لطفاً دوباره بگو؛ گوش چپم مرخصیه!",
            "این پیام به کمیته تخم‌مرغ‌ها گزارش شد!"
        ]

        send(chat_id, random.choice(unknown), group_menu())

    else:
        formal_replies = {
            "سلام": "سلام. چطور می‌توانم راهنمایی‌تان کنم؟",
            "خوبی": "ممنون. چطور می‌توانم کمکتان کنم؟",
            "ممنون": "خواهش می‌کنم.",
            "خداحافظ": "خدانگهدار. روز خوبی داشته باشید."
        }

        reply = formal_replies.get(
            txt,
            "پیام شما دریافت شد. لطفاً از گزینه‌های منو استفاده کنید."
        )

        send(chat_id, reply, PRIVATE_MENU)


# ================= GLOBAL STATES =================

gift_waiting = {}


# ================= POLLING =================

def run_bot():
    print("====================================")
    print(" QOQOLI POQOLI BOT 3.3")
    print(" BALE + PYDROID 3")
    print(" BOT STARTED")
    print("====================================")

    offset = None

    while True:
        try:
            payload = {
                "timeout": POLL_TIMEOUT,
                "allowed_updates": ["message"]
            }

            if offset is not None:
                payload["offset"] = offset

            result = api("getUpdates", payload)

            if not result.get("ok"):
                time.sleep(3)
                continue

            updates = result.get("result", [])

            for update in updates:
                offset = update["update_id"] + 1

                try:
                    message = update.get("message")

                    if message:
                        handle_message(message)

                except Exception as e:
                    print("MESSAGE ERROR:", e)

            time.sleep(0.5)

        except KeyboardInterrupt:
            print("BOT STOPPED")
            save_data()
            break

        except Exception as e:
            print("MAIN ERROR:", e)
            time.sleep(5)


# ================= RUN =================

if __name__ == "__main__":

    if (
        TOKEN == "توکن_جدید_ربات_را_اینجا_قرار_بده"
        or not TOKEN.strip()
    ):
        print("ERROR: PLEASE SET YOUR NEW BALE TOKEN")

    elif (
        ADMIN_PASSWORD == "رمز_قوی_خودت_را_اینجا_قرار_بده"
        or not ADMIN_PASSWORD.strip()
    ):
        print("ERROR: PLEASE SET YOUR ADMIN PASSWORD")

    else:
        run_bot()
