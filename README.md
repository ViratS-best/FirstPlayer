# FIRSTPLAYER

FirstPlayer is a custom integrated audio and radio PCB utilizing an ESP32 microcontroller, RDA5807M FM tuner, and PCM5102A audio DAC!

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/ViratS-best/FirstPlayer/tree/main/hardware)

<img width="3967" height="4033" alt="fd656dfa00a849b287fdbe5ce19d3faa_T" src="https://github.com/user-attachments/assets/04da8d0d-3c67-45e7-90db-1b5d1eac8b0b" />

<img width="581" height="533" alt="image" src="https://github.com/user-attachments/assets/04c47282-1f13-4ec1-8b0e-cf6a1675104e" />

# BoM
| Component | Qty | Price(total) |
| ---- | ----- | ----- |
| PCB | 5 | $4.00 |
| PCBA | 2 | $60.09 |
| ESP32-S3-WROOM-1 | 1 | $3.18 |
| Shipping | | $38.16 |
| Total | | $105.43 |

<img width="1365" height="601" alt="image" src="https://github.com/user-attachments/assets/c9c7e3ef-ae29-42c0-b4dc-b2030dda0f50" />


<img width="784" height="212" alt="image" src="https://github.com/user-attachments/assets/d3926fa7-6765-46c7-84d2-8aab949b04d7" />



# Disclaimer
I took inspiration from this repo: https://github.com/Sarwesvaran/hi-res-audio-player-esp32
I also did use ai to understand what the code was doing and understand how I could write something that would be product-specific. However not used to write the code

# Hardware design
I started the project off by deciding what microcontroller to use.. I decided on this:

<img width="340" height="478" alt="image" src="https://github.com/user-attachments/assets/cfb854b6-25af-4d59-a57a-3fb4110caefd" />


Next, I used a PCM5012A which is a DAC that amplifies micrcontroller output:

<img width="865" height="584" alt="image" src="https://github.com/user-attachments/assets/fa69fefc-263e-4b65-bf41-f21082e53466" />


OLED screen:

<img width="780" height="537" alt="image" src="https://github.com/user-attachments/assets/997420e2-ac00-4a6b-9e11-b4a7ecad3f73" />


I also used a FM Stereo Radio Module RDA5807M :


<img width="412" height="450" alt="image" src="https://github.com/user-attachments/assets/21a1b9ee-a0b0-49fc-a78e-d734f4202a86" />


And an audio jack:

<img width="895" height="577" alt="image" src="https://github.com/user-attachments/assets/d2854aa7-a42d-4491-95fa-efda014b3f85" />


Next I used a TP4056-42-ESOP8 module which charges the battery:

<img width="764" height="530" alt="image" src="https://github.com/user-attachments/assets/a8f4b45a-a137-4461-bac8-2e0b2549756e" />


and a USB C (don't worry! A8 & B8 are no connect!) :

<img width="526" height="600" alt="image" src="https://github.com/user-attachments/assets/c219c0ca-a920-43d4-8a74-9d1d80ce99e9" />


I also used a voltage booster:

<img width="648" height="391" alt="image" src="https://github.com/user-attachments/assets/dedb0928-d098-4a9d-a8c0-3aa9ca2d6cc1" />


Along with a switch and a battery pin connecter:

<img width="558" height="282" alt="image" src="https://github.com/user-attachments/assets/9bf70bbc-5423-4bb3-b613-6e33ac027090" />

Someone on Reddit told me that there were problems with my schematic.

Specifically on this part:

<img width="933" height="578" alt="image" src="https://github.com/user-attachments/assets/5a56c46f-4da1-4e54-998c-ae46687f9110" />


Basically the ouput drivers are attached to the smae net and this will cause heavy distortion or pure silence...

So I fixed it:

<img width="709" height="367" alt="image" src="https://github.com/user-attachments/assets/11d98399-1ea2-4564-9282-be361c02cb38" />


Now just route it and your done!
