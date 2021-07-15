# What is this package about?

This R package initially was created to verify how the changes made to opalR, RCurl, and other dependent libraries may affect the development of DataSHIELD client-side functions. Through time, "dsConnectClient" became a natural platform to develop a technique that should capture client-side and server-side errors. In the short to medium term, DataSHIELD developers are empowered with useful information that will help them refining code, when server-side functions are integrated within client-side functions. In the long term, DataSHIELD analyst should report with more ease issue; the information provided should help their debugging process occurring more smoothly. 

Additionally, DataSHIELD analysts and developers are given the opportunity to declare server objects with specific data types. Analysts and developers are empowered to bring clarity and more control about the server-side variables.

## Error catching 
The original idea discussed was to capture errors code thrown by server-side and client-side functions. Then, a central mechanism to manage "analyst-friendly" error messages would display an appropriate message. A function referred as "ds.error" would use again OpalR and the function "DSI::datashield.error", to match the error code to the message. It was only feasible for one package. So, the author will compromise, at the moment, as more textual message included in the code. 


The author would prefer some cryptic error codes being communicated between servers and clients, to prevent inferential disclosure and security breach. However the structure of R packages may bring some barriers to achieve this goal. She has explored the use of share error code and messages using data files, but without any success.

# Functions 
The package has some functions that wrap DSI equivalent. For that reason, backward compliancy has been strongly considered and future development can benefit from the advantageous features of those functions.

## ds.aggregate 
Wraps DSI::datashield.aggregate function and DSI::datashield.error to capture both client-side and server-side errors.


 



 