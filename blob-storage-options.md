Hana SDI Adapter for Azure Data Lake 
https://community.sap.com/t5/technology-blog-posts-by-members/hana-sdi-adapter-for-azure-data-lake/ba-p/13469888

Using SDI FileAdapter to write to Azure file share 
https://community.sap.com/t5/technology-blog-posts-by-sap/using-sdi-fileadapter-to-write-to-azure-file-share/ba-p/13493905

2. Azure Logic Apps (Best for Event-Driven / Lightweight Workflows)

If you want a pipeline that triggers instantly the moment a new file is dropped into your Azure File Share, use Azure Logic Apps.

    How it works: Use the Azure Files connector trigger, such as "When a file is added or modified (properties only)" or "When a file is created (V2)".

    Action: Follow it with the Blob Storage connector action "Create blob" or "Upload blob" to automatically push the file over to your container.

## Azure SDK

https://github.com/microsoft/ABAP-SDK-for-Azure