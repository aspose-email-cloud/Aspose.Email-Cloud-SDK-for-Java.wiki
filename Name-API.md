Name API supports:
- Person's gender detection ([aiNameGenderize](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameGenderize))
- Format name ([aiNameFormat](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameFormat))
- Compare names ([aiNameMatch](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameMatch))
- Expand name into list of possible alternatives ([aiNameExpand](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameExpand))
- Complete name ([aiNameComplete](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameComplete))
- Parse out a person's name from an email address ([aiNameParseEmailAddress](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameParseEmailAddress))
- Parse name to components ([aiNameParse](https://github.com/aspose-email-cloud/aspose-email-cloud-java/blob/master/docs/EmailApi.md#AiNameParse))

See examples below:
- Detect a person's gender by name
```java
ListResponseOfAiNameGenderHypothesis result = api
        .aiNameGenderize(new AiNameGenderizeRequestData("John Cane", null, null, null, null, null));
// the result contains a list of hypothesis about a person's gender.
// all hypothesis include score, so you can use the most scored version,
// which will be the first in a list:
System.out.println(result.getValue().get(0).getGender()); //prints "Male"
```
- Format person's name using defined format
```java
AiNameFormatted result = api.aiNameFormat(
        new AiNameFormatRequestData("Mr. John Michael Cane", null, null, null, null, "%t%L%f%m", null));
System.out.println(result.getName()) // prints "Mr. Cane J. M."
```
- Compare the names to find out if they belong to the same person or not
```java
final String first = "John Michael Cane";
final String second = "Cane J.";
AiNameMatchResult result = api
        .aiNameMatch(new AiNameMatchRequestData(first, second, null, null, null, null, null));
System.out.println(result.getSimilarity() >= 0.5); //prints "true", names look similar
```
- Expand a person's name into a list of possible alternatives
```java
String name = "Smith Bobby";
AiNameWeightedVariants result = api
        .aiNameExpand(new AiNameExpandRequestData(name, null, null, null, null, null));
for (AiNameWeighted weighted : result.getNames()) {
    System.out.println(weighted.getName()); //prints "Mr. Smith", "B. Smith", etc.
}
```
- Get k most probable names for given starting characters

```java
String prefix = "Dav";
AiNameWeightedVariants result = api
        .aiNameComplete(new AiNameCompleteRequestData(prefix, null, null, null, null, null));
for (AiNameWeighted weighted : result.getNames()) {
    System.out.println(prefix + weighted.getName()); //prints "David", "Dave", "Davis", etc.
}
```
- Parse out a person's name from an email address

```java
String address = "john-cane@gmail.com";
ListResponseOfAiNameExtracted result = api
        .aiNameParseEmailAddress(
            new AiNameParseEmailAddressRequestData(
                address, null, null, null, null, null));
String givenName = null;
String surname = null;
for(AiNameExtracted extracted: result.getValue()) {
    for(AiNameExtractedComponent component: extracted.getName()) {
        if (component.getCategory().equals("GivenName")) {
            givenName = component.getValue();
        }
        if (component.getCategory().equals("Surname")) {
            surname = component.getValue();
        }
    }
}
System.out.println("Given name is " + givenName); // "John"
System.out.println("Surname is " + surname); // "Cane"
```