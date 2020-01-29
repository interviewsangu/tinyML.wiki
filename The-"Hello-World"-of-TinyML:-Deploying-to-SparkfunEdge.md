Compile the binary
The following command will download the required dependencies and then compile a binary for the SparkFun Edge:

make -f tensorflow/lite/micro/tools/make/Makefile TARGET=sparkfun_edge hello_world_bin
The binary will be created in the following location:

tensorflow/lite/micro/tools/make/gen/sparkfun_edge_cortex-m4/bin/hello_world.bin
Sign the binary
The binary must be signed with cryptographic keys to be deployed to the device. We'll now run some commands that will sign our binary so it can be flashed to the SparkFun Edge. The scripts we are using come from the Ambiq SDK, which is downloaded when the Makefile is run.

Enter the following command to set up some dummy cryptographic keys we can use for development:

cp tensorflow/lite/micro/tools/make/downloads/AmbiqSuite-Rel2.2.0/tools/apollo3_scripts/keys_info0.py \
tensorflow/lite/micro/tools/make/downloads/AmbiqSuite-Rel2.2.0/tools/apollo3_scripts/keys_info.py
Next, run the following command to create a signed binary:

python3 tensorflow/lite/micro/tools/make/downloads/AmbiqSuite-Rel2.2.0/tools/apollo3_scripts/create_cust_image_blob.py \
--bin tensorflow/lite/micro/tools/make/gen/sparkfun_edge_cortex-m4/bin/hello_world.bin \
--load-address 0xC000 \
--magic-num 0xCB \
-o main_nonsecure_ota \
--version 0x0
This will create the file main_nonsecure_ota.bin. We'll now run another command to create a final version of the file that can be used to flash our device with the bootloader script we will use in the next step:

python3 tensorflow/lite/micro/tools/make/downloads/AmbiqSuite-Rel2.2.0/tools/apollo3_scripts/create_cust_wireupdate_blob.py \
--load-address 0x20000 \
--bin main_nonsecure_ota.bin \
-i 6 \
-o main_nonsecure_wire \
--options 0x1
You should now have a file called main_nonsecure_wire.bin in the directory where you ran the commands. This is the file we'll be flashing to the device.

![](https://blogfiles.pstatic.net/MjAyMDAxMjlfNzEg/MDAxNTgwMjYzNzY4OTMy.TkCPftkWkUfvdrJiOWehT-9AN83ILxaWRgYROjAXYZ4g._ukEztcdpwektq4zjPK3TTdcOd0zf4qZG4yk91ED7Hgg.PNG.sangwoo3179/Screenshot_from_2020-01-29_10-39-57.png?type=w3)

![](https://blogfiles.pstatic.net/MjAyMDAxMjlfMTk4/MDAxNTgwMjYzNzY5Mjcy.exSjaBUWfNrBA5VXLPeyA9TruAUMgCwOOgrhw3LCuPwg.wWnXEtVA5-cYovR1GhPPJglgHpmBEznT9CVe4QDHwaUg.PNG.sangwoo3179/Screenshot_from_2020-01-29_10-41-02.png?type=w3)

![](https://blogfiles.pstatic.net/MjAyMDAxMjlfMjc2/MDAxNTgwMjYzNzY5OTAw.DaFYVpDJv-_-bBYKAFrlViuct0DLz5TlSVz8V02MWl4g.ZftireIDycn375xgkSGQKFIwfnNZK56z7PjP7zFMZsog.PNG.sangwoo3179/Screenshot_from_2020-01-29_10-41-23.png?type=w3)

![](https://blogfiles.pstatic.net/MjAyMDAxMjlfNjMg/MDAxNTgwMjYzNzcwMjQ4.6Q2fHDhOidN6DQ4X5R4WUsmtP2k_HHWlpUtkFe1lfXAg.0kT_yLLA9Ij39FlZ9SNbkG1TWcmon2RU-Wb1vHJyysog.PNG.sangwoo3179/Screenshot_from_2020-01-29_10-55-37.png?type=w3)

![](https://blogfiles.pstatic.net/MjAyMDAxMjlfNjcg/MDAxNTgwMjYzNzcwNTg0.hGKWPZ1yTxhE7h_VLmZ4LAk6_fYm8DigQ9Ln9mVZJk8g.124JmjlSs_CxRUfGsOWC_NxIWCna-NNugjx18IAhgAUg.PNG.sangwoo3179/Screenshot_from_2020-01-29_11-04-10.png?type=w3)


![](https://blogfiles.pstatic.net/MjAyMDAxMjlfMTUz/MDAxNTgwMjY0NDI3MTA4.qPM5_bWoMp_1cnpe53k8D2R02WAN8n36LWWITRJdRqog.DbQwDMmnudKf4LIU6aFbBN7Ah1MJyksj5TrejjC2OUEg.GIF.sangwoo3179/SmartSelect_20200129-110637_Video_Player.gif?type=w3)