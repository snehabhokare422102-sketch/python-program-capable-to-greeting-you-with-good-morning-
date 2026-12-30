# python-program-capable-to-greeting-you-with-good-morning-
create the python program capable to greeting you with good morning ,good afternoon , good evening .
from datetime import datetime 
name = input("enter your name :")
hour = datetime.now().hour
if 5<=hour<12:
    print("Good Morning", name,"🌞")
elif 12<=hour<18:
    print("Good Afternoon", name,"⛅")
elif 18<=hour<21:
    print("Good Evening", name,"🌙")
else:
    print("Good Night", name,"🌙")
