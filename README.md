# Sidestore-ClashMi
Use ClashMi to replace LocalDevVPN / StosVPN. Resolves issues some carriers have with gsa.apple.com.


# Tutorial (with illustrations)
1. Download [Clash Mi](https://apps.apple.com/us/app/clash-mi/id6744321968) from a non-mainland Apple Store account [Free Software]

   <img width="550" height="216" alt="image" src="https://github.com/user-attachments/assets/dab0e86c-6090-463f-a206-bc754a1c4b88" />

2. Add your proxy provider subscription link, then connect the VPN. If you have multiple subscription links and want to merge them, you can [download the full proxy-providers configuration file](https://github.com/tom-snow/Sidestore-ClashMi/raw/refs/heads/master/profile_full.yaml)

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/27c09a4f-a740-4d6f-94bd-ededd96bd437" />

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/89904122-24ce-4116-894d-3ed9d1a2fce6" />

3. Tap Core Settings -> Overwrite. (The screenshots are from the desktop version; the interface is slightly different, but that doesn't matter.)

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/3ca7f71d-039b-4db2-9cdf-9ac9e472583e" />

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/96a37d08-cb06-44b3-a22f-4140791f3ef3" />

4. Copy any of the links below. (You can also download the file and import it.)

〖Recommended〗 Core Overwrite Configuration (small file)
```
https://github.com/tom-snow/Sidestore-ClashMi/raw/refs/heads/master/profile_overwrite_min.yaml
```

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/9d65f2ee-1e25-4405-841a-f13d7f3965ca" />


~~JS Full Overwrite Configuration (full routing)~~ 〖Clash Mi does not yet support JS overwrite〗
```
https://github.com/tom-snow/Sidestore-ClashMi/raw/refs/heads/master/overwrite_mihomo.js
```

Full TUN Configuration (you can download and modify some parameters yourself)
```
https://github.com/tom-snow/Sidestore-ClashMi/raw/refs/heads/master/profile_overwrite_tun.yaml
```

5. Import the overwrite configuration (you can use Import from Clipboard for quick addition, or Add Configuration Link to fill it in manually) and save.

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/efbc9763-dea8-4bc3-afbe-8e9f18eec864" />

6. Enable the overwrite configuration, disconnect the VPN, and then reconnect.

   <img width="384" height="661" alt="image" src="https://github.com/user-attachments/assets/53927a26-ccac-45c9-ab9e-3c98b8960778" />


7. Open SideStore to test the result.

PS: If you see the error `The data couldn’t be read because it isn’t in the correct format.` or something similar (the progress bar during signing doesn't reach 1/3), mainly check your network connection and verify whether `gsa.apple.com` is going through the proxy. The simplest fix is to enable global mode.

# FAQ

[【Click here to view】](https://github.com/tom-snow/Sidestore-ClashMi/issues/5)
