# Python-Rabbit-Location-Tracker
"A 2D coordinate-based program in Python that maps user input to a nested list grid, simulating a rabbit movement on a 3x3 map."
import sys

# 1. بناء الخريطة (Nested Lists) - مصفوفة 3x3
row1 = ["🌿", "🌿", "🌿"]
row2 = ["🌿", "🌿", "🌿"]
row3 = ["🌿", "🌿", "🌿"]
map = [row1, row2, row3]

# 2. عرض الخريطة للمستخدم
print("Welcome to the Rabbit Map! 🐇")
print(f"{row1}\n{row2}\n{row3}")

# 3. استقبال الإحداثيات
position = input("Where do you want to put the rabbit? Enter column and row (e.g., 23): \n")

# 4. التأكد أن المستخدم أدخل رقمين فقط (تأمين الكود - Validation)
if len(position) != 2:
    print("Error: Please enter exactly 2 digits (e.g., 13).")
    sys.exit() # يغلق البرنامج إذا أخطأ المستخدم

# 5. تفكيك النص واستخراج الأرقام
column = int(position[0]) # الرقم الأول (العمود)
row = int(position[1])    # الرقم الثاني (الصف)

# 6. التأكد أن الأرقام بين 1 و 3 (تجنب IndexError)
if row > 3 or column > 3 or row < 1 or column < 1:
    print("Error: The map is only 3x3. Enter numbers between 1 and 3.")
else:
    # 7. نقل الأرنب (نطرح 1 لأن بايثون يبدأ العد من الصفر)
    map[row - 1][column - 1] = "🐇"

    # 8. عرض النتيجة النهائية
    print("\nSuccess! The rabbit has moved:")
    print(f"{row1}\n{row2}\n{row3}")
