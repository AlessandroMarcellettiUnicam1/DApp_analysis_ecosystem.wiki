Welcome to the DApp_analysis_ecosystem wiki!
## Extraction
The extraction enables users to extract execution data. Here we provide a brief overview of the extraction page.
<img width="1398" alt="Screenshot 2025-05-28 alle 15 50 13" src="https://github.com/user-attachments/assets/0d6584a4-62c5-4f2c-bfee-45e41d1c125d" />

The figure shows the extraction page. This contains several features to extract execution data from an identified smart contract and access other pages. The various panels (i-iv) allow the configuration of the parameters necessary for selecting the target smart contract and triggering the extraction. After extracting data, the right-side panel (v) displays a preview of the obtained log, which can be downloaded in JSON or CSV. Finally, the remaining buttons provide access to the other pages (vi). 


## Query
The application stores each extracted transaction in the MongoDB collection of the target smart contract and the query page allows to search these transactions according to several filters.

<img width="1022" alt="Screenshot 2025-05-28 alle 16 26 12" src="https://github.com/user-attachments/assets/325e6301-1c9e-49e9-a8d7-94d3510bfaf1" />

1. **Network selection**: for each network the application creates a database, so for the transaction query, it is necessary to choose the correct database (i.e. the network in which the transaction has been executed);
2. **Query Configuration**: Based on the field configured, the user can choose one or more transactions.
    1. Transaction Hash: retrieves only one transaction with the corresponding transaction hash;
    2. Contract Address: retrieves all the transactions from the corresponding collection;
    3. Sender: retrieves all the transactions sent by the corresponding sender address;
    4. Gas Used From and Gas Used To: retrieves all the transactions with the gas used in the corresponding range;
    5. Activity: retrieves all the transactions that invoked the chosen method;
    6. Block Number From and Block Number To: retrieves all the transactions with the block number in the corresponding range;
    7. Timestamp From and Timestamp To: retrieves all the transactions with the timestamp in the corresponding range;
3. **Query outcome**: it shows the outcome of the query in the JSON format that can be downloaded with the JSON button

The _Query Page_ continues with the following image showing additional information that can be provided to filter the transactions:

***

<img width="1022" alt="Screenshot 2025-05-28 alle 16 27 05" src="https://github.com/user-attachments/assets/810d9087-8166-49db-9ce0-11254c913474" />

1. **Query Configuration**: the configuration of the filters proceeds with the selection of the information present in the "Inputs", "Storage 


      1 State", "Internal Transactions" and "Events" of the transactions.

      2 Inputs: the transactions can be selected according to the Input ID, Input Name, Type and Input Value;

      3 Storage State: the transactions can be selected according to the Variable ID, Variable Name, Type, Variable Value and Variable Raw Value;

      4 Internal Transactions: the transactions can be selected according to the Call ID, Call Type and To;

      5 Events: the transactions can be selected according to the Event ID and Event Name;


2. **Query Buttons**: the _SEARCH_ button starts the execution of the query while the _CLEAR ALL FIELDS_ button removes all the fields added
The parameters of the _Query Configuration_ can be combined to create more filters, except for the _Transaction Hash_ since it identifies only one specific transaction.

## Troubleshooting
In this section the possible issues that can occur during the usage of the application are explored.

## Proxy Contract
When the target smart contract is a proxy contract it is easy to obtain the storage state of the transactions empty. This because the logic of these transactions is handled by the implementation contract linked to this proxy contract. For this reason it is suggested to change the address of target smart contract with that one of the implementation contract.

## Hardhat version
Be careful with the hardhat versions, as each may handle the features in several ways. An example is the management of the opcodes: the previous versions map the `SHA3` opcodes with the keyword SHA3, while the current version used in the application (2.22.6) changed it in `KECCAK`.

## Providers selection
If it is necessary to add a new provider the user has to ensure the following:

* The availability of the `debug_traceTransactions` method since the application uses this method to extract the opcodes for the analysis
* The possibility to fork the networks from the chosen provider