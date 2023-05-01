# How to get set up with the UADS app on your device
## Windows
1. Remove all versions of Node on device if any exist
2. Download Node Version Manager and install npm and node (node version must be >= 12 and <= 16)<br>
[Node Version Manager – nvm Install Guide](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/)
3. Install yarn
[Installation | Yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable)
4.Clone the uads-member-app repository
5.Open a terminal, enter the client folder using ```cd client``` then run ```yarn install``` to install dependencies
6. Create a file called ‘.env’ with the following content inside the client folder<br>
	> *BASE_URL=http://localhost:9002*<br>
	> *API_KEY=AIzaSyCrlN9M3inv_lDEqBoa3AodLxhpvYd_iwI*<br>
7. Open a new terminal, enter the server folder using ```cd server``` then run ```yarn install``` to install necessary packages<br>
8. In MongoDB, Security → Database Access, click + Add New Database User<br>
	> Choose ReadAndWriteAdmin in Built-in role <br>
	> Fill the other information and click Add User <br>
	> You will need to create a username and password <br>
9. Create a file called ‘.env’ with the following content inside the server folder<br>
(Replace **UserName** and **Password** with the actual username and password of the mongodb database user you have created in step 9)<br>
> *MONGODB_URI = mongodb+srv://{UserName}:{Password}@uads-cluster.sw67y.mongodb.net/ > retryWrites=true&w=majority*<br>
> *PORT = 9002*<br>
> *NODE_ENV = development*<br>
10. Run ```npm install mongodb```<br>
11. Run ```yarn run dev``` to start on default port 9002<br>
12. Return to the client terminal and run ```yarn start```<br>
13. Follow the expo instructions. Press ```w``` to start the webpack server<br> 


## Mac

1. Remove all versions of node from device if it exists<br>
2. Utilise Node Version Manager and install npm and node <br>
	> [Node Version Manager – nvm Install Guide](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) <br>
3. If your node version is above 18 or below 16, switch to node version 16.14.2 
	> Some other versions not tested by the team may also work <br>
4. Install yarn <br>
	> [Installation | Yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable)<br>
5. Clone the repo<br>
6. Open a terminal, enter the client folder using ```cd client``` then run ```yarn install``` to install dependencies <br>
7. Create a file called ‘.env’ with the following content inside the client folder<br>
	> *BASE_URL=http://localhost:9002*<br>
	> *API_KEY=AIzaSyCrlN9M3inv_lDEqBoa3AodLxhpvYd_iwI*<br>
8. Open a new terminal, enter the server folder using ```cd server``` then run ```yarn install``` to install necessary packages<br>
9. In MongoDB, Security → Database Access, click + Add New Database User<br>
	> Choose ReadAndWriteAdmin in Built-in role <br>
	> Fill the other information and click Add User <br>
	> You will need to create a username and password <br>
10. Create a file called ‘.env’ with the following content inside the server folder<br>
(Replace **UserName** and **Password** with the actual username and password of the mongodb database user you have created in step 9)<br>
> *MONGODB_URI = mongodb+srv://{UserName}:{Password}@uads-cluster.sw67y.mongodb.net/ > retryWrites=true&w=majority*<br>
> *PORT = 9002*<br>
> *NODE_ENV = development*<br>
11. Run ```npm install mongodb```<br>
12. Run ```yarn run dev``` to start on default port 9002<br>
13. Return to the client terminal and run ```yarn start```<br>
14. Follow the expo instructions. Press ```w``` to start the webpack server<br> 