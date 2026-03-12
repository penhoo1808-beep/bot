import requests
import json
import time

BOT_TOKEN = "8006410208:AAHUULWMBZDoBjWnJD-ryvyGZvs4zgl6AM8"
URL = f"https://api.telegram.org/bot{BOT_TOKEN}"

users_file = "users.json"

# Load danh sách user
try:
    with open(users_file, "r") as f:
        users = json.load(f)
except:
    users = []

# Lưu user mới
def save_user(user_id):
    if user_id not in users:
        users.append(user_id)
        with open(users_file, "w") as f:
            json.dump(users, f)
        print("Đã lưu user:", user_id)

# Gửi tin nhắn
def send_message(chat_id, text):
    requests.post(URL + "/sendMessage", data={
        "chat_id": chat_id,
        "text": text
    })

# Broadcast
def broadcast(text):
    for user in users:
        send_message(user, text)
        time.sleep(0.3)

offset = 0

print("Bot đang chạy...")

while True:

    r = requests.get(URL + "/getUpdates", params={"offset": offset})
    data = r.json()

    for update in data["result"]:

        offset = update["update_id"] + 1

        if "message" in update:

            message = update["message"]
            user_id = message["from"]["id"]
            text = message.get("text", "")

            save_user(user_id)

            # Lệnh start
            if text == "/start":
                send_message(user_id, "Xin chào! Bạn đã được lưu vào danh bạ bot. Bot này sẽ tự động gửi link cho bạn thông qua đoạn chat này!!")

            # Broadcast
            if text.startswith("/broadcast "):
                msg = text.replace("/broadcast ", "")
                broadcast(msg)

    time.sleep(2)
