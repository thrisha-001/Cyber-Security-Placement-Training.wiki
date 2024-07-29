DAY - 01
# What is Wireshark?
> Wireshark is a network packet analyzer. A network packet analyzer presents captured packet data in as much detail as possible. Wireshark is available for free, is open source and is one of the best packet analyzers available today.

**STEP 1**: Wireshark is a pre-installed tool in kali linux. Open the Wireshark,
check the internet connectivity and select the interface.

![image](https://github.com/user-attachments/assets/936bfad6-e83d-438e-944f-39ac4cca665d)

**STEP 2**: In browser, test with a website. We have used testifire.net website,
then open the login page.

![image](https://github.com/user-attachments/assets/d5d4b21c-49d1-4c77-96d8-09a4c1b0da9c)

**STEP 3**: Try to login, we may not be able to login but we can capture the
username and password with the help of Wireshark.

![image](https://github.com/user-attachments/assets/b4219135-3de6-4fd3-9326-dc5f6b08c9e5)

**STEP 4**: Now switch to Wireshark, use the command :
http.request.method==“POST”.

![image](https://github.com/user-attachments/assets/e78de29a-da06-494f-bcd1-ae194511740a)

**STEP 5**: Captured http packets will be displayed and in that we need to find
http packet we used for the website.

![image](https://github.com/user-attachments/assets/2eae4ebe-0c0a-4b66-a2d2-ca12b042f29b)

**STEP 6**: If we click the packet of the website, username and password will
be displayed.

![image](https://github.com/user-attachments/assets/93c28460-2bff-49cc-8f95-c93a7f1656c0)

