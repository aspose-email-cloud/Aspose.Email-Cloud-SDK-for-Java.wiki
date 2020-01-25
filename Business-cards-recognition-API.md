This is a business card scanner, which allows you to convert captured business card and name card images into a vCard format to store contacts. Convert images into VCard file.
![Business card recognition](images/bcr.jpg)
Use [aiBcrParseStorage](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#aibcrparsestorage) methods to recognize VCard from image located on storage:
```java
// Upload business card image to storage
String storage = "First Storage"; //Your storage name
//Supports different image formats: PNG, JPEG, BMP, TIFF, GIF, etc.
String fileName = "someFileName.png";
String folder = "some/folder/path/on/storage";
String filePath = folder + "/" + fileName;
byte[] fileBytes = IOUtils.toByteArray(
    new FileInputStream("some/business/card/image/on/disk.png"));
api.uploadFile(new UploadFileRequestData(
    filePath,
    fileBytes,
    storage));
//Business card recognition results will be saved to outFolderPath:
String outFolderPath = "some/other/folder/path/on/storage";
api.createFolder(new CreateFolderRequestData(outFolderPath, storage));
// Call business card recognition action
ListResponseOfStorageFileLocation result = api.aiBcrParseStorage(
    new AiBcrParseStorageRequestData(
        new AiBcrParseStorageRq(
            null,
            //We can process multiple images in one request
            Arrays.asList(new AiBcrImageStorageFile(
                true,   //Flag isSingle determines that image contains single VCard or more.
                        //Only single VCard on image variant is supported in current version.
                new StorageFileLocation(storage, folder, fileName))),
            new StorageFolderLocation(storage, outFolderPath))));
// Get file name from recognition result
// result.getValue() can contain multiple files,
// if we sent multicard images or multiple images
StorageFileLocation contactFile = result.getValue().get(0);
// You can download the VCard file, which produced by the recognition method ...
byte[] contactBytes = api.downloadFile(new DownloadFileRequestData(
    contactFile.getFolderPath() + "/" + contactFile.getFileName(),
    contactFile.getStorage(),
    null));
String contactFileContent = new String(contactBytes, StandardCharsets.UTF_8);
//... and print it
System.out.println(contactFileContent);
// Also, you can get VCard object properties’ list using Contact API
HierarchicalObject contactProperties = api.getContactProperties(
    new GetContactPropertiesRequestData(
        "VCard",
        contactFile.getFileName(),
        contactFile.getFolderPath(),
        contactFile.getStorage()));
// All VCard’s properties are available as a list.
// Complex properties are represented as hierarchical structures.
// Let's print all primitive properties’ values:
for (BaseObject property: contactProperties.getInternalProperties()) {
    if (property.getType().equals("PrimitiveObject")) {
        PrimitiveObject primitive = (PrimitiveObject)property;
        System.out.println("Property name: " +
            primitive.getName() +
            " value: " +
            primitive.getValue());
    }
}
```

If image is not located on storage yet, it can be converted to Base64 and parsed using [aiBcrParse](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#aibcrparse) methods:
```java
//Read image from file and convert it to Base64 string
byte[] fileBytes = IOUtils.toByteArray(
    new FileInputStream("some/business/card/image/on/disk.png"));
String fileBase64 = Base64.encodeToString(fileBytes, false);
ListResponseOfHierarchicalObject result = api.aiBcrParse(new AiBcrParseRequestData(
    new AiBcrBase64Rq(null, Arrays.asList(new AiBcrBase64Image(true, fileBase64)))));
//Result contains all recognized VCard objects (only the one in our case)
HierarchicalObject contactProperties = result.getValue().get(0);
//VCard object is available as a list of properties, without any external calls:
for (BaseObject property: contactProperties.getInternalProperties()) {
    if (property.getType().equals("PrimitiveObject")) {
        PrimitiveObject primitive = (PrimitiveObject)property;
        System.out.println("Property name: " +
            primitive.getName() +
            " value: " +
            primitive.getValue());
    }
}
```