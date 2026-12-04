# golodomor45000
типо мой первый проект на github:/
with open("data/clients.txt", "r", encoding="utf-8") as file:
    lines = file.readlines()#открытие чтение
    
new_client = "ID:003: Новиков Артем: возраст: 27: Город Уфа\n"
#добавление новой строки
result =[]

for line in lines:
    result.append(line)
    if "ID: 002" in line:
        result.append(new_client)
#добавляем новою строку но заменяем ее
with open("data.clients.txt", "w", encoding="utf-8") as file:
    file.writelines(result)
