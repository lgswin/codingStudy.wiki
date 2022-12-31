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



