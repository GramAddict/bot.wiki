![multiple_devices](https://user-images.githubusercontent.com/3959458/97770255-e2f53400-1b31-11eb-8c67-433f388cba18.gif)

Since of v1.6.0 you're able to run the script on multiple devices simultaneously. However, one running script can handle only one device, so you'll have to start multiple script instances.

**You don't have to copy the code!**

Simply open another terminal window and run the same script from there. But before you do it, you'll have to find out your devices' identifiers. That's pretty simple: run good old `adb devices`. E.g. that's my output when 3 devices connected:

<img width="534" alt="Screen Shot 2020-06-27 at 3 57 44 PM" src="https://user-images.githubusercontent.com/3959458/97770263-f6a09a80-1b31-11eb-9d71-adae67f0aa11.png">

Thus "2443de990e017ece", "192.168.8.111:5555", "emulator-5554" are my devices identifiers. Now follow these steps for each device you want to run the script on:

1. Open a new terminal window in the GramAddict directory
2. `pipenv shell`
3. `python run.py --device <your device identifier> ...some other args...`

That's it!
The script stores each account's interaction data in a separate folder. So you can safely run the same code for different accounts: they won't intersect.

P.S. To run the script on multiple devices via WiFi (like on the gif higher), follow the instructions [in the post about connecting via WiFi](https://github.com/GramAddict/bot/wiki/Connect-Android-phone(s)-via-WiFi).