# Adding Tiles

1. Drag the DefaultTile prefab into the scene and zero out the world position.
<img width="476" alt="Screenshot 2024-05-28 at 2 17 12 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/13a5babb-8f0d-4692-aca0-e247c7a3bece">


2. Add a model to the GameObject child of DefaultTile prefab and scale/position as wanted. The model should be the second child of 'GameObject'.
<img width="463" alt="Screenshot 2024-05-28 at 2 20 14 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/499efa16-2411-4620-95b0-91ea5d3105b7">


3. Rename the parent object and drag the tile with the model into the prefabs folder.
<img width="189" alt="Screenshot 2024-05-28 at 2 21 11 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/6797df31-437c-48fd-bee2-f3c796c17551">


3. In Assets/ScriptableObjects/Tiles, right click to create a new Tile scriptable object from the context menu.
<img width="558" alt="Screenshot 2024-05-28 at 2 24 10 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/5d572ab0-3d28-4aa5-a757-5549ef60b94a">

4. Drag the DefaultTile prefab into the Tile scriptable object and select the settings for the tile in the Tile scriptable object.
<img width="446" alt="Screenshot 2024-05-28 at 2 25 20 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/a155ee25-32cf-4d03-a5e0-9ee0ede5e763">


6. In the inspector, add the Tile scriptable object to the TileManager's DifficultyProfile. Add to 'Tile Probabilities' for individually occurring tiles or 'Row Settings' for tiles that occur in rows.
<img width="653" alt="Screenshot 2024-05-28 at 2 34 55 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/a01d8cc4-d6d8-4f22-a15e-51485b9f1a9a">


# Adding Clothing Modules

1. Right click in Scriptable Objects/Clothing and select Module data.
<img width="601" alt="Screenshot 2024-05-28 at 2 38 21 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/f4d23272-3b98-445c-9a26-6d2de3381ef9">


2. Configure the Module Data in the inspector
<img width="652" alt="Screenshot 2024-05-28 at 2 41 09 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/cb0470f8-c690-4f46-b753-d884ff68f9dd">


3. Add the new Module Data to the list in Module Manager
<img width="832" alt="Screenshot 2024-05-28 at 2 42 29 PM" src="https://github.com/LiamMcKenzie/ScaredKrow/assets/90590035/5687f2c9-62f1-426b-9b9e-7c9cb46c6e6b">
