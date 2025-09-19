main.py
import logging
import random
from telegram import Update, ChatPermissions
from telegram.ext import (
    Application, CommandHandler, MessageHandler, filters,
    ContextTypes
)

# =========================
# إعدادات البوت
# =========================
TOKEN = "8301050197:AAGK5dUNrHsR8cZx4TPkjnTLD8zq8jA2zpE"
OWNER_ID = 7004054533  # آيدي مالك البوت

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s", level=logging.INFO
)

# =========================
# دوال مساعدة
# =========================
async def send_log(context: ContextTypes.DEFAULT_TYPE, text: str):
    """إرسال لوج للمالك"""
    try:
        await context.bot.send_message(chat_id=OWNER_ID, text=f"📋 LOG:\n{text}")
    except:
        pass

# =========================
# أوامر أساسية
# =========================
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "👋 أهلاً بيك! أنا بوت متعدد المهام 🚀\nاكتب /help حتى تشوف كل أوامري ❤️"
    )
    await send_log(context, f"🟢 {update.effective_user.first_name} استخدم /start")

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = """
✧︙مرحبا بك في قائمة أوامر البوت 👇

— — — — — — — — —
🔐 أوامر الحماية:
✧ /ban (بالرد) ← حظر
✧ /unban (ايدي) ← رفع الحظر
✧ /mute (بالرد) ← كتم
✧ /unmute (بالرد) ← رفع الكتم

👑 أوامر المالك:
✧ رفع، تنزيل مالك
✧ رفع، تنزيل منشئ
✧ رفع، تنزيل مدير
✧ تفعيل/تعطيل الألعاب
✧ تفعيل/تعطيل التحشيش
✧ مسح نقاط، رسائل

🎮 قائمة الألعاب:
✧ انمي، مختلف، عكس
✧ حزوره، معاني، بات
✧ خمن، ترتيب، سمايلات
✧ رياضيات، انكليزي
✧ صراحه، لو خيروك
✧ اعلام، عواصم
✧ اكس او، حجره ورقه مقص

😂 أوامر التحشيش:
✧ رفع/تنزيل ألقاب
✧ نسبة الحب، الرجولة، الذكاء
✧ شنو رايك به/بهاي
✧ انطي هديه، بوسه، صيحه

💡 ملاحظات:
- أغلب الألعاب تشتغل كـ ردود عشوائية
- فقط المالك (ID: {OWNER_ID}) يوصله اللوج
"""
    await update.message.reply_text(text)

# =========================
# أوامر الحماية
# =========================
async def ban(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.reply_to_message:
        user = update.message.reply_to_message.from_user
        await update.message.chat.ban_member(user.id)
        await update.message.reply_text(f"🚫 تم حظر {user.mention_html()}", parse_mode="HTML")
        await send_log(context, f"🚫 {user.first_name} ({user.id}) تم حظره بالقروب.")

async def unban(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if context.args:
        user_id = int(context.args[0])
        await update.message.chat.unban_member(user_id)
        await update.message.reply_text("✅ تم رفع الحظر.")
        await send_log(context, f"✅ المستخدم {user_id} تم رفع الحظر عنه.")

async def mute(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.reply_to_message:
        user = update.message.reply_to_message.from_user
        await update.message.chat.restrict_member(user.id, ChatPermissions(can_send_messages=False))
        await update.message.reply_text(f"🔇 تم كتم {user.mention_html()}", parse_mode="HTML")
        await send_log(context, f"🔇 {user.first_name} ({user.id}) تم كتمه بالقروب.")

async def unmute(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.reply_to_message:
        user = update.message.reply_to_message.from_user
        await update.message.chat.restrict_member(user.id, ChatPermissions(can_send_messages=True))
        await update.message.reply_text(f"🔊 تم رفع الكتم عن {user.mention_html()}", parse_mode="HTML")
        await send_log(context, f"🔊 {user.first_name} ({user.id}) تم رفع الكتم عنه.")

# =========================
# الألعاب (عشوائية)
# =========================
games = {
    "انمي": ["ناروتو", "إيتاشي", "غوكو", "ليفاي"],
    "حزوره": ["ما هو الشي الذي يمشي بلا أرجل؟ (الوقت)", "شي له 4 أرجل ولا يمشي؟ (الكرسي)"],
    "رياضيات": ["5+7=?", "12*3=?"],
    "صراحه": ["هل تحب شخص حالياً؟", "سر ما يعرفه أحد عنك؟"],
}

async def game_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text.strip()
    if text in games:
        reply = random.choice(games[text])
        await update.message.reply_text(f"🎮 {reply}")

# =========================
# ترحيب
# =========================
async def welcome(update: Update, context: ContextTypes.DEFAULT_TYPE):
    for member in update.message.new_chat_members:
        text = f"🎉 أهلاً {member.mention_html()} في المجموعة ❤️\nاكتب /help حتى تعرف أوامري 😉"
        await update.message.reply_text(text, parse_mode="HTML")
        await send_log(context, f"👋 عضو جديد: {member.first_name} ({member.id}) دخل القروب.")

# =========================
# تشغيل البوت
# =========================
def main():
    app = Application.builder().token(TOKEN).build()

    # أوامر أساسية
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_command))

    # أوامر الحماية
    app.add_handler(CommandHandler("ban", ban))
    app.add_handler(CommandHandler("unban", unban))
    app.add_handler(CommandHandler("mute", mute))
    app.add_handler(CommandHandler("unmute", unmute))

    # الألعاب
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, game_handler))

    # ترحيب
    app.add_handler(MessageHandler(filters.StatusUpdate.NEW_CHAT_MEMBERS, welcome))

    app.run_polling()

if __name__ == "__main__":
    main()
