\#include "minecraftpe/client/gui/TButton.h"
TButton
-
TButton은 아래와 같은 버튼입니다.<br/>
![TButton](http://i.imgur.com/YXE24Kx.png)<br/>



Member functions
-
|함수명|파라메터|설명|
|:----:|:-:|:-:|
|생성자||TButton을 생성합니다|
|제거자||TButton을 제거합니다|
|init|MinecraftClient|객체를 초기화 합니다|

How to use
-
	MinecraftClient minecraftClient;
	
	Touch::TButton *tbutton = new Touch::TButton(0, "Text", NULL, false);
	tbutton->init(minecraftClient);

.. 계속 이어집니다..