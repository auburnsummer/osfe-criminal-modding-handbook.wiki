**Section 1: Installing Mono**

 1. Open the Terminal by pressing Command+Space and type in "Terminal".
 2. Type in the command `mono --version` and press Enter.
 3. If you get a "command not found" error, you'll need to install Mono from [here](https://www.mono-project.com/docs/getting-started/install/mac/). If Mono is already installed, proceed to Section 2.
 4. Verify that Mono has installed correctly by entering `mono --version` into the Terminal.

**Section 2: Installing the illegal modding tools**

 1. Download the latest version of the [modding tools](https://github.com/auburnsummer/osfe-criminal-modding-handbook/releases).
 2. Start from a fresh copy of OSFE.
 3. Right click on OSFE, and select "Show Package Contents".
 4. Navigate to Contents->Resources->Data->Managed.
 5. Copy the **contents** of the `manual` directory into the Managed directory.
 6. Create a **backup** of the Assembly-CSharp.dll file.
    * If you want to remove the modding tools, simply restore this Assembly-CSharp.dll.
 7. Open the Terminal (press Command+Space and type in "Terminal").
 8. Type in `cd` into the terminal, press space, but **don't press Enter yet.**
 9. **Drag** the Managed window into the Terminal.
    * The Terminal will now read `cd` and then the path to the Managed directory.
 10. Press Enter. The Terminal will now be in the Managed directory.
     * Here's a gif showing steps 8-10: ![gif](https://user-images.githubusercontent.com/37142182/52159861-ead23b00-26f5-11e9-8989-a4d674d8764b.gif)
 11. In the Terminal, run the command: `mono MonoMod.exe Assembly-CSharp.dll`. MonoMod will run and create a new file called `MONOMODDED_Assembly-CSharp.dll`
 12. Rename MONOMODDED_Assembly-CSharp.dll to Assembly-CSharp.dll. Replace the existing file.
 13. Run the game at least once.
 14. Now, you can edit the game files at `~/Library/Application Support/unity.Thomas Moon Kang.OneStepFromEden/DataFiles`
     * The `Library` folder is hidden, so you'll have to press Command+Shift+G to go to it. 