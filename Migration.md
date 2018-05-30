# Java v6.0.0 Release Migration Guide:
This guide will help you migrate from version 5.5.0 to version 6.0.0 of the Java SDK.

There weren't many breaking changes in this release, and the ones that were made were mostly parameter deletions/renames, which can be seen in the [changelog](https://github.com/watson-developer-cloud/java-sdk/wiki/Changelog).

The main change that might be tricky is the old `getProfileAsCSV()` method in the Personality Insights service. This has been renamed to `profileAsCsv()` and now returns an `InputStream` as opposed to a `String`.

If you need to update your code to fit this new method and would like to keep a `String` value, you can do the following with Google's [Guava](https://github.com/google/guava) library:

```java
InputStream result = service.profileAsCsv(options, true).execute();
String profileString = CharStreams.toString(new InputStreamReader(result, "UTF-8"));
```

or this with Apache's [Commons IO](https://commons.apache.org/proper/commons-io/) library:

```java
InputStream result = service.profileAsCsv(options, true).execute();
String profileString = IOUtils.toString(result, "UTF-8");
```

There are many other options, but the above should be easy fixes.

# Java v5.0.1 Release Migration Guide:
This guide will help you migrate from version 4.2.1 to version 5.0.1 of the Java SDK by highlighting the major changes.

The services that this guide will cover are: **Natural Language Classifier**, **Speech to Text**, and **Text to Speech**. The other services should have very few, if any, breaking changes, and the [changelog](https://github.com/watson-developer-cloud/java-sdk/wiki/Changelog) should suffice in terms of making necessary changes.

### Method Name Changes
With the 5.0.1 release, the three services specified above are now being programmatically generated, so the changes seen in this release should mirror those seen in the rest of the services in the [4.0.0 release](https://github.com/watson-developer-cloud/java-sdk/wiki/Migration#java-40-release-migration-guide).

One of these changes is that most method names for Natural Language Classifier, Speech to Text, and Text to Speech have been changed. The new names can be found in the [changelog](https://github.com/watson-developer-cloud/java-sdk/wiki/Changelog).

### Options Models
The other major change is the prevalent use of `Options` models. The new service methods (with the exception of `recognizeUsingWebSocket()`) in Speech to Text) accept a single `Options` model. This model is built using the `Builder` pattern and accepts the parameters that would've been passed in the 4.2.1 version of the SDK, plus whatever new ones have been added.

Here's an example of calling the `recognize()` method in Speech to Text:

```java
SpeechToText service = new SpeechToText();
service.setUsernameAndPassword(<username>, <password>);

File audio = new File("resources/audio.wav");
RecognizeOptions options = new RecognizeOptions.Builder()
  .audio(audio)
  .contentType(RecognizeOptions.ContentType.AUDIO_WAV)
  .smartFormatting(true)
  .build();
SpeechRecognitionResults results = service.recognize(options).execute();
```

Again, this pattern should be familiar to anyone using the SDK since the version 4.0.0 release, and now the experience is consistent across all services. All tests have been updated as well and can be used as extra guidance on how to use the new methods/models.

# Java 4.0 Release Migration Guide:
This guide will highlight the major changes in the SDK and how to update your code accordingly. **All changes in this guide are breaking changes unless otherwise specified.**

The following services are now being generated programmatically:

- Discovery
- Conversation
- Natural Language Understanding
- Tone Analyzer
- Language Translator
- Personality Insights
- Visual Recognition. 

It's important to note that with so many of the services being moved to automated generation, there are many minor changes to class organization, naming, etc. **Therefore, this list is not exhaustive.** However, we hope that this new approach will result in more consistent, maintainable code going forward.

Since most of this release was focused on the new approach of generating the SDKs, many of the changes are broad and encompassed in the first section below. Any service-specific changes will come afterward.

## General Changes Related to Auto-Generation

#### "Options" Classes

Before, some service methods had option parameters passed directly. An example of this can be found when creating a counterexample in the old Conversation service:

```java
String workspaceId = "id";
String counterExampleText = "This is an old example of creating a counterexample";
ExampleResponse response = service.createCounterexample(workspaceId, counterExampleText).execute();
```

This was inconsistent, as other methods, even within the same service, sometimes used a separate "options" class to package the parameters. This change can be seen in the new release with the same method as above:

```java
String workspaceId = "id";
String counterExampleText = "This is the new way to create a counterexample";
CreateCounterexampleOptions createOptions 
    = new CreateCounterexampleOptions.Builder(workspaceId, counterExampleText).build();
Counterexample response = service.createCounterexample(createOptions).execute();
```

This pattern should now be consistent across all of the listed services at the top of this guide, generally with "options' classes being split into "create", "update", "delete", etc.

#### Handling Dynamic Object Properties
*This is not a breaking change.*

Some objects returned by Watson services can have dynamic properties attached to them which are unspecified in the API reference and based on application-specific conditions. These can now be handled in classes which extend `DynamicModel`. Here is an example of this in the Conversation service:

```java
MessageResponse response = service.message(requestOptions).execute();
Context context = response.getContext();

// This property is specific to your application
String dynamicProperty = (String) context.get("dynamicStringProperty");
```

Classes extending `DynamicModel` are backed by a `HashMap<String, Object>` and can therefore be treated as such for the purposes of handling these dynamic properties.

#### `InputStream` File Parameters
*Whether this is a breaking change or not will depend on the specific method.*

Previously, methods which accepted files did so using the `File` type. This is still supported in some methods, but the preferred standard in the generated services is to accept an `InputStream` with the option of also specifying the content type and/or the name. As files can also be converted to an `InputStream`, this adds flexibility to what kind of data can be passed to our services.

Here's an explicit example of the change found in the Visual Recognition service:

```java
// Previous version with a File parameter
File image = new File("image.jpg");
ClassifyImagesOptions options = new ClassifyImagesOptions.Builder()
    .imagesFile(image)
    .build();
VisualClassification result = service.classify(options).execute();
```
```java
// New version, converting the file to a FileInputStream
InputStream imageStream = new FileInputStream("image.jpg");
ClassifyOptions options = new ClassifyOptions.Builder()
    .imagesFile(imagesStream)
    .build();
ClassifiedImages result = service.classify(options).execute();
```

As mentioned earlier, it's now possible to explicitly specify the file content type. The easiest way to specify this is as a constant in the `HttpMediaType` utility class. For example:

```java
InputStream imageStream = new FileInputStream("images.zip");
ClassifyOptions options = new ClassifyOptions.Builder()
    .imagesFile(imagesStream)
    .imagesFileContentType(HttpMediaType.APPLICATION_ZIP)
    .build();
ClassifiedImages result = service.classify(options).execute();
```

#### Removed Deprecated Services
Dialog, Language Translation, and Personality Insights v2 have been completely removed from this version of the SDK.

## Discovery

#### Delete Method Response

All methods related to deletion now return `void`.

Before:
```java
DeleteDocumentRequest deleteRequest =
    new DeleteDocumentRequest.Builder(environmentId, collectionId, documentId).build();
DeleteDocumentResponse deleteResponse = discovery.deleteDocument(deleteRequest).execute();
```

Now:
```java
DeleteDocumentOptions deleteOptions = 
    new DeleteDocumentOptions.Builder(environmentId, collectionId, documentId).build();

// No return value
discovery.deleteDocument(deleteOptions).execute();
```

The response code will give information as to whether a request failed or not.

## Conversation

The main Conversation service class has been renamed from "ConversationService" to "Conversation" to be more consistent with the naming convention of the other services.