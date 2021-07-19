## Why Layering
The code will be separated into distinct layers of code for several reasons. For one, it allows development to move forward in a parallel style. And second, the code can be scaled. And third, the code can be secured more so than in a single layer.

## Layering Style
The code will be layered into three general categories:

User - User Interface - API - Server Resources

The user will browse to the primary url which will serve the user interface code with Angular. When the ui needs data, it will go to the API rather than directly to a server resource. For example, to get data from a document database like MongoDb or Firestore, the API will directly access it, not the ui. Then the API can be whitelisted with the document database.
