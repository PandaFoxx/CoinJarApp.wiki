# Getting Started with CoinJarApp

## Retrieve the source code
1. Either clone or download ZIP from this repository [link](https://github.com/PandaFoxx/CoinJarApp).
  - If you chose to download, then extract the contents to a folder of your choosing.
2. Navigate into the source folder `CoinJarApp-main`.

## Compile and run the project
1. Using Visual Studio (preferably 2019) open either `CoinJar.sln` or `CoinJarApp.csproj`.
2. Accept the security warning prompt.
3. From the Solution Explorer (View > Solution Explorer)
4. Right click on the project `CoinJarApp`
5. Choose Debug > Start New Instance
6. This will launch the project using IIS Express.

## Using the API
1. The project is configured to run with the URL `http://localhost:44351`
2. Use a client tool like [Postman](https://www.postman.com/) or anything that can make HTTP requests other than just GET.
3. Send an `HTTP GET` request to `https://localhost:44351/data/total` to see results of `GetTotalAmount()`.
4. Send an `HTTP POST` request to `https://localhost:44351/data/add?amount=&volume=` to `AddCoin()`.
5. Send an `HTTP DELETE` request to `https://localhost:44351/data/reset` to `Reset()`.

## Alternatively
- The app has been released to my Azure portal and can also be used from this endpoint: [https://coinjarapp.azurewebsites.net](https://coinjarapp.azurewebsites.net)

## Troubleshooting
1. Data is written to a flat text file called `data.txt` in the root of the project. If the file fails to save, make sure that the correct permissions are set on the project folder. (Properties > Security > Full Control)
2. IISExpress is the base "server" for hosting the API, however the app can be hosted in IIS or on an online server should IISExpress not be available.