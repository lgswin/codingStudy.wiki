Refs)
## 나도코딩 GUI 편
https://www.youtube.com/watch?v=bKPIcoou9N8 <br>
## Tkinter Course - Python Tutorial에서 그래픽 사용자 인터페이스 만들기
https://www.youtube.com/watch?v=YXPyB4XeYLA <br>

<br><br>


# Gui 기본틀

```
from tkinter import * 

root = Tk()
root.title("제목 없음 - Windows 메모장") # 제목
root.geometry("640x480") # 창 크기 조정


root.resizable(False, False) # 실행 후 크기 조정 (x, y)
root.mainloop()
```
# 버튼만들기
```
btn = Button(root, text="클릭", command=change) # Button(어디에넣을지(root = 창전체), 텍스트정하기, change() 실행하기)
btn.pack() # 버튼 팩하기
```

# 레이블
```
label1 = Label(root, text="안녕하세요") # Label('')
label1.pack()
```

# 이미지랑 단어 랜덤 프로젝트


```
from tkinter import * # Import the required libraries
from PIL import Image, ImageTk
import random

win=Tk() # root가 아니라 win입니다
win.geometry("700x350") # Set the size of the tkinter window

images = ["gui_project2/icon1.png", "gui_project2/icon2.png", "gui_project2/icon3.png"] # images

x = random.randrange(0,3) # randomnumber
image=Image.open(images[x]) # Load the image
img=image.resize((200, 200))# Resize the image in the given (width, height)

my_img=ImageTk.PhotoImage(img) # Conver the image in TkImage
label=Label(win, image=my_img) # Display the image with label
label.pack()

def change(): # func change
    y = random.randrange(0,3) # randomnumber
    image2=Image.open(images[y]) # load image2
    img2=image2.resize((200, 200)) # resize image2

    global my_img2 # my_img2 = global
    my_img2=ImageTk.PhotoImage(img2) # In PIL(ImageTk(뭔지모름)) make img2 
    label.config(image=my_img2) # change the label

btn = Button(win, text="클릭", command=change) # button: do func change
btn.pack()

words = ["accolade (noun)", "circumvent (verb)", "dearth (noun)", "jargon (noun)", "labor (noun)", "ludicrous (adjective)", "malice (noun)", "mettle (noun)"] # 단어정하기
z = random.randrange(0,len(words)) # z = (0부터 단어길이)가 랜덤 범위임

label2=Label(win, text=words[z]) # words리스트에 z번째의 단어 텍스트로 보여주기
label2.pack()

def word_change():
    c = random.randrange(0,len(words)) # c =  ''
    label2.config(text=words[c]) # label2의 텍스트를 c로 바꾸기

btn = Button(win, text="클릭", command=word_change) # 버튼을 누르면 word_change함수를 실행함
btn.pack() # 버튼패킹

win.mainloop()
```

# 텍스트 쓰기

```
txt = Text(root, width = 30, height = 5) # Text(텍스트를 어디에 넣을지, 가로길이, 세로길이) 크기는 마음대로 조정하세요
txt.pack() 

txt.insert(END, "글자를 입력하세요") #텍스트안에 글자쓰기 (END, 뭐라고 쓸지) END는 끝까지라는 뜻입니다

e = Entry(root, width = 30) # Entry(어디에 넣을지, 가로길이) 크기는 마음대로 조정하세요
e.pack()

e.insert(0, "한 줄만 입력해요") # 엔트리안에 글자쓰기 (0, 뭐라고 쓸지)

'''
