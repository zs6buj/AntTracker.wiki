
To build and flash AntTracker in the Arduino IDE for a STM32 Blue pill, follow these steps:


In the Arduino IDE, click on **File**, then **Preferences**, then open the **Additional Boards Manager URLs**, add this line:

`https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json`

and click **OK**

Now navigate to **Sketch, Include Library, Manage Libraries..**

![](https://i.imgur.com/wqzfajK.jpg)

and search for STM32


![](https://i.imgur.com/wHFQUwv.jpg)

Install the latest core for**STM32 MCU based boards**

Now click on **Tools** along the top line, then select **Boards** and **"STM32 board groups (Boards .. number)"**, then click on "**Generic STM32F1 series**"

![](https://i.imgur.com/hC8wC3O.jpg)

Go back to **Tools**,  and now select **Board part number**: **"BluePill F103CB (or C8 with 128k)"**

![](https://i.imgur.com/xZPowWv.jpg)

Go back to **Tools**, and now select **"U(S)ART support: Enabled (no generic 'Serial')"**

The reason for this is that the default setting results in both Serial and Serial1 using the same UART. Right now I'm not sure why this happens, but I will try to track it down. To get 'round this obvious problem, we map the "serial" identifiers(s) to UART numbers ourselves in the code.

![](https://i.imgur.com/SYeSmtp.jpg)

We will use the STMCubeProgrammer to upload  and flash our firmware, so again select **Tools**, then **Upload method: "STM32CubeProgrammer (Serial)** 

If you have not installed the STMCubeProgrammer on your system, it may be downloaded [here](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stm32cubeprog.html?dl=yfTiyN4o0Q4QcbCAC1MhKA%3D%3D%2CKTFqq80W6T7VufvCFJfFYq2dekleQ8BfLOhywo%2FPFxfQfDKvWhkbpxuQuUljItkDMkX1N9B%2BoGGZZ%2BRWXBvfovwkJ9ApkPGndMltgM9Mj0H%2F7qYfw%2BCA9W0oZKXymRrZCZWHCj%2Fw5ByKQtbGp5US1cWJpQJSCHWVg92Gx3PIIWFtakjQnebswyVVrNIvCZFyLBlr5sxgS0tQkakk88stLMV93SZSx4am1u7c5lbr1ffgC0yrlgR7h56LtSR7OkewxOtiEbRSunM7KP6oX4lYzmms%2BF2bZQkB6RZeFYPufgYPlxD7eX0lPWi69TlT51v4sNZ5s%2F7yOytguYuLf4eYPKsJnYORu0mF6Ek8IrUiAb%2FC9MvoZil781UjAp%2BTwO3d#get-software)

![](https://i.imgur.com/NlAKRqa.jpg)


Finally,  click **Tools**, then **Port** to select the correct serial port for your upload.