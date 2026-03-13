import asyncio
import logging
import time
import json
import os
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, ContextTypes, MessageHandler, filters
from telegram.error import BadRequest
import requests

BOT_TOKEN = "8789685709:AAE8NdxHkLUdVj-ipvPHSgvbq1Lwm9TJla8"
AUTHORIZED_IDS = [8753322724]

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('bot_forever.log', encoding='utf-8'),
        logging.StreamHandler()
    ]
)

def is_authorized(user_id):
    return user_id in AUTHORIZED_IDS

def is_owner(user_id):
    return user_id in [7571550566, 6839268626, 6223470876]

sp_messages = []
user_stats = {}
filters_dict = {}
banned_users = set()
broadcast_users = set()
username_mapping = {}
should_stop = False
active_tasks = set()
auto_translate = {}

SP_MESSAGES_FILE = "sp_messages.json"
USER_STATS_FILE = "user_stats.json"
FILTERS_FILE = "filters.json"
BANNED_USERS_FILE = "banned_users.json"
BROADCAST_FILE = "broadcast_users.json"
USERNAME_MAPPING_FILE = "username_mapping.json"
AUTO_TRANSLATE_FILE = "auto_translate.json"

def load_data():
    global sp_messages, user_stats, filters_dict, banned_users, broadcast_users, username_mapping, auto_translate
    try:
        if os.path.exists(SP_MESSAGES_FILE):
            with open(SP_MESSAGES_FILE, 'r', encoding='utf-8') as f:
                sp_messages = json.load(f)
    except:
        sp_messages = []
    
    try:
        if os.path.exists(USER_STATS_FILE):
            with open(USER_STATS_FILE, 'r', encoding='utf-8') as f:
                user_stats = json.load(f)
    except:
        user_stats = {}
    
    try:
        if os.path.exists(FILTERS_FILE):
            with open(FILTERS_FILE, 'r', encoding='utf-8') as f:
                filters_dict = json.load(f)
    except:
        filters_dict = {}
    
    try:
        if os.path.exists(BANNED_USERS_FILE):
            with open(BANNED_USERS_FILE, 'r', encoding='utf-8') as f:
                banned_users = set(json.load(f))
    except:
        banned_users = set()
    
    try:
        if os.path.exists(BROADCAST_FILE):
            with open(BROADCAST_FILE, 'r', encoding='utf-8') as f:
                broadcast_users = set(json.load(f))
    except:
        broadcast_users = set()
    
    try:
        if os.path.exists(USERNAME_MAPPING_FILE):
            with open(USERNAME_MAPPING_FILE, 'r', encoding='utf-8') as f:
                username_mapping = json.load(f)
    except:
        username_mapping = {}
    
    try:
        if os.path.exists(AUTO_TRANSLATE_FILE):
            with open(AUTO_TRANSLATE_FILE, 'r', encoding='utf-8') as f:
                auto_translate = json.load(f)
    except:
        auto_translate = {}

def save_sp_messages():
    try:
        with open(SP_MESSAGES_FILE, 'w', encoding='utf-8') as f:
            json.dump(sp_messages, f, ensure_ascii=False)
    except:
        pass

def save_user_stats():
    try:
        with open(USER_STATS_FILE, 'w', encoding='utf-8') as f:
            json.dump(user_stats, f, ensure_ascii=False)
    except:
        pass

def save_filters():
    try:
        with open(FILTERS_FILE, 'w', encoding='utf-8') as f:
            json.dump(filters_dict, f, ensure_ascii=False)
    except:
        pass

def save_banned_users():
    try:
        with open(BANNED_USERS_FILE, 'w', encoding='utf-8') as f:
            json.dump(list(banned_users), f, ensure_ascii=False)
    except:
        pass

def save_broadcast_users():
    try:
        with open(BROADCAST_FILE, 'w', encoding='utf-8') as f:
            json.dump(list(broadcast_users), f, ensure_ascii=False)
    except:
        pass

def save_username_mapping():
    try:
        with open(USERNAME_MAPPING_FILE, 'w', encoding='utf-8') as f:
            json.dump(username_mapping, f, ensure_ascii=False)
    except:
        pass

def save_auto_translate():
    try:
        with open(AUTO_TRANSLATE_FILE, 'w', encoding='utf-8') as f:
            json.dump(auto_translate, f, ensure_ascii=False)
    except:
        pass

load_data()

async def stop_all_tasks():
    global should_stop
    should_stop = True
    for task in active_tasks.copy():
        task.cancel()
    active_tasks.clear()
    await asyncio.sleep(0.1)
    should_stop = False

async def fast_send_message(context, chat_id, text):
    try:
        await context.bot.send_message(chat_id=chat_id, text=text)
        await asyncio.sleep(0.03)
        return True
    except Exception as e:
        logging.error(f"Send error: {e}")
        return False

async def update_user_stats(user_id):
    try:
        user_id_str = str(user_id)
        if user_id_str not in user_stats:
            user_stats[user_id_str] = {'command_count': 1, 'last_seen': time.time()}
        else:
            user_stats[user_id_str]['command_count'] += 1
            user_stats[user_id_str]['last_seen'] = time.time()
        save_user_stats()
    except:
        pass

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        await update.message.reply_text("You are not authorized to use this bot")
        return
    
    broadcast_users.add(user_id)
    save_broadcast_users()
    await update_user_stats(user_id)
    
    response = "Bot Commands\n\n"
    response += "Attack Commands:\n"
    response += "/fastattack [user_id] - Fast attack\n"
    response += "/attack [user_id] - Normal attack\n"
    response += "/sp [username] - Spam user\n"
    response += "/stop - Stop all attacks\n\n"
    
    response += "Message Commands:\n"
    response += "/save [message] - Save message\n"
    response += "/splist - List saved messages\n"
    response += "/spclear - Clear saved messages\n\n"
    
    response += "ID Commands:\n"
    response += "/id [@username/reply] - Get user ID\n\n"
    
    response += "Admin Commands:\n"
    response += "/admin [user_id] - Add admin\n"
    response += "/adminlist - List admins\n"
    response += "/admindel [user_id] - Remove admin\n\n"
    
    response += "Broadcast Commands:\n"
    response += "/broadcast [message] - Send to all\n"
    response += "/forward - Forward replied message\n"
    response += "/share [message] - Share bot link\n\n"
    
    response += "Filter Commands:\n"
    response += "/filter [word] [reply] - Add filter\n"
    response += "/filters - List filters\n"
    response += "/stopfilter [word] - Remove filter\n\n"
    
    response += "Ban Commands:\n"
    response += "/ban [user_id] - Ban user\n"
    response += "/unban [user_id] - Unban user\n"
    response += "/banlist - List banned users\n\n"
    
    response += "User Commands:\n"
    response += "/users - User statistics\n"
    response += "/userlist - List user IDs\n"
    response += "/ls - Top users\n\n"
    
    response += "Translation Commands:\n"
    response += "/tr [text] - Translate text\n"
    response += "/autotranslate [on/off] - Auto translate\n\n"
    
    response += "Statistics:\n"
    response += "/stats - Bot statistics"
    
    await update.message.reply_text(response)

async def save_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not context.args:
        await update.message.reply_text("Usage: /save [message]")
        return
    
    message = ' '.join(context.args)
    sp_messages.append(message)
    save_sp_messages()
    await update.message.reply_text(f"Saved: {message}")

async def splist_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not sp_messages:
        await update.message.reply_text("No saved messages")
        return
    
    response = "Saved Messages:\n\n"
    for i, msg in enumerate(sp_messages, 1):
        response += f"{i}. {msg}\n"
    await update.message.reply_text(response)

async def spclear_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    sp_messages.clear()
    save_sp_messages()
    await update.message.reply_text("All messages cleared")

async def id_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if update.message.reply_to_message:
        replied_user = update.message.reply_to_message.from_user
        response = f"User ID: {replied_user.id}\n"
        response += f"Username: @{replied_user.username or 'No username'}"
        await update.message.reply_text(response)
        return
    
    if context.args:
        username = context.args[0].replace('@', '')
        try:
            user = await context.bot.get_chat(f"@{username}")
            response = f"User ID: {user.id}\nUsername: @{username}"
            await update.message.reply_text(response)
        except:
            await update.message.reply_text("User not found")
        return
    
    await update.message.reply_text("Reply to user or use /id @username")

async def fastattack_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not context.args:
        await update.message.reply_text("Usage: /fastattack [user_id]")
        return
    
    try:
        target_user_id = int(context.args[0])
        if target_user_id in [7571550566, 6839268626, 6223470876]:
            attacker_username = update.effective_user.username or "Unknown"
            chat_id = update.message.chat_id
            await update.message.reply_text(f"@{attacker_username} tried to attack Owner")
            return
        
        if not sp_messages:
            await update.message.reply_text("No messages to send")
            return
        
        username = None
        if str(target_user_id) in username_mapping:
            username = username_mapping[str(target_user_id)]
        else:
            try:
                user = await context.bot.get_chat(target_user_id)
                if user.username:
                    username = user.username
                    username_mapping[str(target_user_id)] = username
                    save_username_mapping()
            except:
                await update.message.reply_text("Invalid user ID")
                return
        
        if user_id in banned_users:
            await update.message.reply_text("You are banned")
            return
        
        chat_id = update.message.chat_id
        start_msg = await update.message.reply_text("Starting attack")
        
        async def attack_task():
            global should_stop
            try:
                while not should_stop:
                    for message in sp_messages:
                        if should_stop:
                            break
                        full_message = f"@{username} {message}"
                        await fast_send_message(context, chat_id, full_message)
                    if not should_stop:
                        await asyncio.sleep(0.3)
                await start_msg.edit_text("Stopped")
            except:
                await start_msg.edit_text("Error")
        
        task = asyncio.create_task(attack_task())
        active_tasks.add(task)
        task.add_done_callback(active_tasks.discard)
        
    except ValueError:
        await update.message.reply_text("Invalid user ID")

async def attack_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not context.args:
        await update.message.reply_text("Usage: /attack [user_id]")
        return
    
    try:
        target_user_id = int(context.args[0])
        if target_user_id in [7571550566, 6839268626, 6223470876]:
            attacker_username = update.effective_user.username or "Unknown"
            await update.message.reply_text(f"@{attacker_username} tried to attack Owner")
            return
        
        if not sp_messages:
            await update.message.reply_text("No messages to send")
            return
        
        username = None
        if str(target_user_id) in username_mapping:
            username = username_mapping[str(target_user_id)]
        else:
            try:
                user = await context.bot.get_chat(target_user_id)
                if user.username:
                    username = user.username
                    username_mapping[str(target_user_id)] = username
                    save_username_mapping()
            except:
                await update.message.reply_text("Invalid user ID")
                return
        
        if user_id in banned_users:
            await update.message.reply_text("You are banned")
            return
        
        chat_id = update.message.chat_id
        start_msg = await update.message.reply_text("Starting attack")
        
        async def attack_task():
            global should_stop
            try:
                while not should_stop:
                    for message in sp_messages:
                        if should_stop:
                            break
                        full_message = f"@{username} {message}"
                        await fast_send_message(context, chat_id, full_message)
                    if not should_stop:
                        await asyncio.sleep(0.5)
                await start_msg.edit_text("Stopped")
            except:
                await start_msg.edit_text("Error")
        
        task = asyncio.create_task(attack_task())
        active_tasks.add(task)
        task.add_done_callback(active_tasks.discard)
        
    except ValueError:
        await update.message.reply_text("Invalid user ID")

async def sp_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not context.args:
        await update.message.reply_text("Usage: /sp [username]")
        return
    
    username = context.args[0].replace('@', '')
    
    if username in ["7571550566", "6839268626", "6223470876"]:
        attacker_username = update.effective_user.username or "Unknown"
        await update.message.reply_text(f"@{attacker_username} tried to attack Owner")
        return
    
    if not sp_messages:
        await update.message.reply_text("No messages to send")
        return
    
    if user_id in banned_users:
        await update.message.reply_text("You are banned")
        return
    
    chat_id = update.message.chat_id
    start_msg = await update.message.reply_text("Starting spam")
    
    async def spam_task():
        global should_stop
        try:
            while not should_stop:
                for message in sp_messages:
                    if should_stop:
                        break
                    full_message = f"@{username} {message}"
                    await fast_send_message(context, chat_id, full_message)
                if not should_stop:
                    await asyncio.sleep(1)
            await start_msg.edit_text("Stopped")
        except:
            await start_msg.edit_text("Error")
    
    task = asyncio.create_task(spam_task())
    active_tasks.add(task)
    task.add_done_callback(active_tasks.discard)

async def stop_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    await stop_all_tasks()
    await update.message.reply_text("Stopped")

async def broadcast_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_owner(user_id):
        return
    
    await update_user_stats(user_id)
    
    if update.message.text:
        message_text = update.message.text.replace('/broadcast ', '').strip()
        has_photo = False
    elif update.message.caption:
        message_text = update.message.caption.replace('/broadcast ', '').strip()
        has_photo = bool(update.message.photo)
    else:
        await update.message.reply_text("Usage: /broadcast [message]")
        return
    
    if not message_text:
        await update.message.reply_text("Usage: /broadcast [message]")
        return
    
    success_count = 0
    fail_count = 0
    progress_msg = await update.message.reply_text("Broadcast started...")
    
    for user in list(broadcast_users):
        try:
            if has_photo and update.message.photo:
                await context.bot.send_photo(chat_id=user, photo=update.message.photo[-1].file_id, caption=message_text)
            else:
                await context.bot.send_message(chat_id=user, text=message_text)
            success_count += 1
            await asyncio.sleep(0.1)
        except:
            fail_count += 1
    
    await progress_msg.edit_text(f"Broadcast completed\nSuccess: {success_count}\nFailed: {fail_count}")

async def forward_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_owner(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not update.message.reply_to_message:
        await update.message.reply_text("Reply to a message")
        return
    
    success_count = 0
    fail_count = 0
    progress_msg = await update.message.reply_text("Forwarding started...")
    
    for user in list(broadcast_users):
        try:
            await update.message.reply_to_message.forward(chat_id=user)
            success_count += 1
            await asyncio.sleep(0.1)
        except:
            fail_count += 1
    
    await progress_msg.edit_text(f"Forward completed\nSuccess: {success_count}\nFailed: {fail_count}")

async def share_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_owner(user_id):
        return
    
    await update_user_stats(user_id)
    
    if not context.args:
        await update.message.reply_text("Usage: /share [message]")
        return
    
    message = ' '.join(context.args)
    bot_username = (await context.bot.get_me()).username
    share_url = f"https://t.me/share/url?url=https://t.me/{bot_username}&text={message}"
    keyboard = [[InlineKeyboardButton("Share Bot", url=share_url)]]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    success_count = 0
    fail_count = 0
    progress_msg = await update.message.reply_text("Sharing started...")
    
    for user in list(broadcast_users):
        try:
            await context.bot.send_message(chat_id=user, text=f"{message}\n\nShare this bot:", reply_markup=reply_markup)
            success_count += 1
            await asyncio.sleep(0.1)
        except:
            fail_count += 1
    
    await progress_msg.edit_text(f"Share completed\nSuccess: {success_count}\nFailed: {fail_count}")

async def stats_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if not is_authorized(user_id):
        return
    
    await update_user_stats(user_id)
    
    total_users = len(user_stats)
    total_commands = sum(stats.get('command_count', 0) for stats in user_stats.values())
    broadcast_count = len(broadcast_users)
    saved_messages = len(sp_messages)
    
    response = f"Total Users: {total_users}\n"
    response += f"To
