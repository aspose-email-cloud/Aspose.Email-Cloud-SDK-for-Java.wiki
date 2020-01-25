There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([createCalendar](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#CreateCalendar)):

```java
String fileName = UUID.randomUUID().toString() + ".ics";
Calendar endDate =(Calendar) startDate.clone();
endDate.set(Calendar.HOUR_OF_DAY, endDate.get(Calendar.HOUR_OF_DAY) + 1);
api.createCalendar(new CreateCalendarRequestData(fileName, new HierarchicalObjectRequest(
    new HierarchicalObject("CALENDAR", null, Arrays.<BaseObject>asList(
        new PrimitiveObject("LOCATION", null, "location"),
        new PrimitiveObject("STARTDATE", null, dateFormat.format(startDate.getTime())),
        new PrimitiveObject("ENDDATE", null, dateFormat.format(endDate.getTime())),
        new HierarchicalObject("ORGANIZER", null, Arrays.<BaseObject>asList(
            new PrimitiveObject("ADDRESS", null, "organizer@am.ru"),
            new PrimitiveObject("DISPLAYNAME", null, "Organizer Name")
        )),
        new HierarchicalObject("ATTENDEES", null, Arrays.<BaseObject>asList(
            new IndexedHierarchicalObject(
                "ATTENDEE", null, 0, Arrays.<BaseObject>asList(
                    new PrimitiveObject("ADDRESS", null, "attendee@am.ru"),
                    new PrimitiveObject("DISPLAYNAME", null, "Attendee Name")
                )
            )
        ))
    )),
    new StorageFolderLocation(storage, folder))));
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([getCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetCalendarModel))
- Save CalendarDto to file on Storage ([saveCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#SaveCalendarModel))
- Get list of iCalendar files from Storage folder ([getCalendarModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetCalendarModelList))
- Get iCalendar file from Storage as AlternateView ([getCalendarModelAsAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetCalendarModelAsAlternate))
- Convert CalendarDto to AlternateView ([convertCalendarModelToAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#ConvertCalendarModelToAlternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/CalendarDto.md) object:

```java
Calendar startDate = Calendar.getInstance();
Calendar endDate = (Calendar) startDate.clone();
endDate.set(Calendar.HOUR_OF_DAY, endDate.get(Calendar.HOUR_OF_DAY) + 1);
CalendarDto calendar = new CalendarDto()
    .addAttendeesItem(new MailAddress("Attendee Name", "attendee@aspose.com", "Accepted"))
    .description("Some description")
    .summary("Some summary")
    .organizer(new MailAddress("Organizer Name", "organizer@aspose.com", "Accepted"))
    .startDate(startDate.getTime())
    .endDate(endDate.getTime())
    .location("Some location");
```
This model could be saved as an .ics file:
```java
StorageFolderLocation folderLocation = new StorageFolderLocation(storage, folder);
String calendarFile = UUID.randomUUID().toString() + ".ics";
api.saveCalendarModel(new SaveCalendarModelRequestData(
    calendarFile,
    new StorageModelRqOfCalendarDto(calendar, folderLocation)));
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/AlternateView.md):
```java
AlternateView alternate = api.convertCalendarModelToAlternate(
    new ConvertCalendarModelToAlternateRequestData(
        new CalendarDtoAlternateRq(calendar, "Create", null)));
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([getEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetEmailModel))
- Save EmailDto to file on storage, using one of supported formats ([saveEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#SaveEmailModel))
- Get list of email documents from Storage folder ([getEmailModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetEmailModelList))
- Send email using built-in client ([sendEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#SendEmailModel))
- Add an email to specified folder in email account ([appendEmailModelMessage](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AppendEmailModelMessage))
- Fetch message from email account ([fetchEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#FetchEmailModel))
- Get messages from email account folder ([listEmailModels](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#ListEmailModels))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/AlternateView.md) from previous example:
```java
EmailDto email = new EmailDto()
    .addAlternateViewsItem(alternate)
    .from(new MailAddress("From Name", "organizer@aspose.com", null))
    .addToItem(new MailAddress("To Name", "attendee@aspose.com", null))
    .subject("Some subject")
    .body("Some body");
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```java
String emailFile = UUID.randomUUID().toString() + ".eml";
api.saveEmailModel(new SaveEmailModelRequestData(
    "Eml", emailFile, new StorageModelRqOfEmailDto(email, folderLocation)));
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```java
//First, if there is no email client account configuration on storage:
//Create an IMAP account
String imapFile = UUID.randomUUID().toString() + ".account";
api.saveMailAccount(new SaveMailAccountRequestData(new SaveEmailAccountRequest(
    "imap.aspose.com", 993, "organizer@aspose.com", "Auto", "IMAP", "IMAP account",
    new StorageFileLocation(storage, folder, imapFile), "OrganizerPassword")));
//Create a SMTP account
String smtpFile = UUID.randomUUID().toString() + ".account";
api.saveMailAccount(new SaveMailAccountRequestData(new SaveEmailAccountRequest(
    "smtp.aspose.com", 465, "organizer@aspose.com", "Auto", "SMTP", "SMTP account",
    new StorageFileLocation(storage, folder, smtpFile), "OrganizerPassword")));
//Then, send the email
api.sendEmailModel(new SendEmailModelRequestData(new SendEmailModelRq(
    imapFile, smtpFile, folderLocation, email)));
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md) ([getContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetContactModel))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md) to Storage ([saveContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#SaveContactModel))
- Get list of VCard files from Storage folder ([getContactModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#GetContactModelList))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md) ([aiBcrParseModel](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiBcrParseModel))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md):
```java
ContactDto contact = new ContactDto()
    .gender("Male")
    .surname("Thomas")
    .givenName("Alex")
    .addEmailAddressesItem(new EmailAddress(
        new EnumWithCustomOfEmailAddressCategory("Work", null),
        "Alex Thomas", true, null, "alex.thomas@work.com"))
    .addPhoneNumbersItem(new PhoneNumber(
        new EnumWithCustomOfPhoneNumberCategory("Work", null),
        "+49211424721", true));
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `value` and `description`. `description` field is used only if `value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```java
number.category(new EnumWithCustomOfPhoneNumberCategory(
    "Custom", "For friends"));
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md) to the storage:

```java
String contactFile = UUID.randomUUID().toString() + ".vcf";
api.saveContactModel(new SaveContactModelRequestData(
    "VCard", contactFile, new StorageModelRqOfContactDto(
        contact, new StorageFolderLocation(storage, folder))));
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/ContactDto.md):
```java
byte[] fileBytes = IOUtils.toByteArray(
    new FileInputStream("some/business/card/image/on/disk.png"));
String fileBase64 = Base64.encodeToString(fileBytes, false);
ListResponseOfContactDto result = api.aiBcrParseModel(new AiBcrParseModelRequestData(
    new AiBcrBase64Rq(null, Arrays.asList(new AiBcrBase64Image(true, fileBase64)))));
ContactDto firstVCard = result.getValue().get(0);
System.out.println(firstVCard.getDisplayName());
```