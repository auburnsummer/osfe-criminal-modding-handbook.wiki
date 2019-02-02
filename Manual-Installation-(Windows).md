 1. Download the latest version of the [modding tools](https://github.com/auburnsummer/osfe-criminal-modding-handbook/releases).
 2. Start from a fresh copy of OSFE.
 3. Navigate to the folder `OneStepFromEden_Demo_Data/Managed`.
 4. Copy the **contents** of the `manual` directory to the `Managed` directory.
 5. Create a **backup** of the Assembly-CSharp.dll file.
    * If you want to remove the modding tools, simply restore this Assembly-CSharp.dll.
 6. **Drag and drop** the Assembly-CSharp.dll file on-top of the `MonoMod.exe`.
 7. MonoMod.exe will run for a little bit, then create a file called `MONOMODDED_Assembly-CSharp.dll`.
 8. Replace the existing Assembly-CSharp.dll with the MONOMODDED_Assembly-CSharp.dll.
 9. Run the game at least once.
 10. Now, you can edit the game files at %userprofile%\AppData\LocalLow\Thomas Moon Kang\One Step From Eden