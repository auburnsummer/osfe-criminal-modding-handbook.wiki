**Note**

This method will only work on v156. For any other versions, or if this method doesn't work, please use the Manual Installation instructions.

 1. Go to the `Managed` folder.
    * macOS: Right click on OSFE and select "Show Package Contents", then go to Contents->Resources->Data->Managed
    * Windows: `OneStepFromEden_Demo_Data/Managed`.
 2. Create a **backup** of the Assembly-CSharp.dll file.
    * If you want to remove the modding tools, simply restore this Assembly-CSharp.dll.
 3. Go to the `prebuilt` directory in the modding tools, and select the appropriate folder for macOS or Windows.
 4. Copy the Assembly-CSharp.dll in the modding tools into Managed, replacing the existing file.
 5. Run the game at least once.
 6. You can now edit the game files at:
    * macOS: `%userprofile%\AppData\LocalLow\Thomas Moon Kang\One Step From Eden`
    * Windows: `%userprofile%\AppData\LocalLow\Thomas Moon Kang\One Step From Eden`