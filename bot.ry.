
import os
from telegram import (
    Update,
    InlineKeyboardButton,
    InlineKeyboardMarkup
)
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
    ContextTypes
)

TOKEN = os.environ["BOT_TOKEN"]

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("📂 Каталог", callback_data="catalog")],
        [InlineKeyboardButton("🛒 Оформить заказ", callback_data="order")],
        [InlineKeyboardButton("📦 Мои заказы", callback_data="orders")],
        [InlineKeyboardButton("💬 Поддержка", callback_data="support")]
    ]

    await update.message.reply_text(
        "🚗 SELL DRIVE LICENSE\n\n"
        "Магазин шуточных водительских сувениров.\n"
        "Все изделия являются образцами и не дают права управления транспортом.",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )

async def buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data in ("catalog", "order"):
        keyboard = [
            [InlineKeyboardButton("М", callback_data="cat_M"),
             InlineKeyboardButton("А1", callback_data="cat_A1")],
            [InlineKeyboardButton("В", callback_data="cat_B"),
             InlineKeyboardButton("С", callback_data="cat_C")]
        ]

        await query.edit_message_text(
            "📂 Каталог сувенирных образцов\n\n"
            "Выберите дизайн категории:",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    elif query.data.startswith("cat_"):
        category = query.data[4:]
        await query.edit_message_text(
            f"Вы выбрали категорию {category}.\n\n"
            "Это сувенирный макет с заметной надписью «ОБРАЗЕЦ».\n"
            "Для оформления заказа обратитесь в поддержку."
        )

    elif query.data == "orders":
        await query.edit_message_text("Пока у вас нет заказов.")

    elif query.data == "support":
        await query.edit_message_text("Напишите администратору магазина.")

def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(buttons))
    app.run_polling()

if __name__ == "__main__":
    main()
