Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [getEmailAsFile](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetEmailAsFile)):
```java
File file = api.getEmailAsFile(
    new GetEmailAsFileRequestData(
        "file.eml", //File name on the Storage
        "Msg",  //desired format
        "First Storage",    //The Storage name
        "folder/on/storage" //File location on the Storage
    ));
```

To convert an email message file from disk to desired format, use [convertEmail](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#ConvertEmail):
```java
byte[] fileToConvert = IOUtils.toByteArray(
    new FileInputStream("file/on/disk"));
File convertedFile = api.convertEmail(new ConvertEmailRequestData(
        "Msg", fileToConvert));
```