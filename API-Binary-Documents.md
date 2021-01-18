| Method | Related Sis Event | Relative Path                                                 |
| ------ | ----------------- | ------------------------------------------------------------- |
| GET    | N/A               | [/api/v1/binary-documents/{id}](#get-apiv1binary-documentsid) |

#### GET /api/v1/binary-documents/{id} ####

The binary documents endpoint is intended for successful retrieval of
the specified binary document.

| Url Query Parameters | Value                                   |
| -------------------- | --------------------------------------- |
| id                   | the id of the specific binary document. |

**_Example Request:_**

   ```HTTP
   GET /api/v1/binary-documents/{id} HTTP/1.1
   Host: <ocas-sis-api-environment>
   Content-Type: application/json
   Authorization: Bearer <token received from identity server>
   Cache-Control: no-cache
   ```

**_Example Response:_**

```HTTP
200 (Success)
Download Test_File.pdf
```

The document extensions are pdf, doc, docx, xls, xlsx, jpg, png, jpeg, tiff, tif, gif, or bmp with a max size of 50MB.
