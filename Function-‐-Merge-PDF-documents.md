# Function - Merge PDF documents

The Merge PDF function allows an authenticated user to upload multiple PDF documents and then create a single PDF document that is storage in the user's storage account and then provided a link to the user to download the file.

## Scope

- When developing the feature it would be assumed that the user is an authenticated user and no check would be made on the route to confirm the user is valid or not.
- The user authentication, app check and other validation logic will be built outside of the function

## Logical Diagram

![Image](./assets/logical-arch-merge-pdfs.drawio.png)\
_Fig 1. Logical flow for merging PDF documents_

## Sequence Diagram

```mermaid
  sequenceDiagram
    actor A as User
    participant B as PDFCreator Web
    participant C as MergePDF Firebase Func
    participant D as Firebase Storage

    A->>B: User navigates to the /mergepdf route
    B-->>B: web app displays the merge PDF view
    A->>B: User uploads a number of PDF files
    B-->>B: web app validates all the PDF files
    B->>B: web app shows a view with a list of PDF files
    alt change sequence
      A->>B: User changes the file
      B-->>B: web app updates the file list
    else remove a file
      A->>B: User clicks on the Remove icon on the PDF file
      B-->>B: web app updates the file list
    else add a file
      A->>B: User clicks on Add File button
      B-->>B: web app updates the file list
    end
    A->>B: User clicks on Merge Files button
    B->>C: POST request /mergepdf
    alt success
      C-->>C: PDF file created
      C->>D: Uploads file to storage location
      D-->>C: response 200 OK<br/>{ attrs: fileUrl }
      C-->>B: response 200 OK<br/>{ message: 'Files merged successfully', attrs: { fileUrl }}
      B-->>B: web app displays download button
      A->>B: User clicks on download file button to complete operation
      B-->>B: web app downloads file to user computer
    else failure
      C-->>C: Error creating PDF file
      C-->>B: response Error 500
      B-->>B: web app displays error message
    end
```
