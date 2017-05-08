AutoParse is a java library that parses XML into user created java objects, using annotations as a guide. Autoparse uses an XmlPullParser and so is particularly well suited for Android applications, but can be used in any java project.

## The Problem
Using an XML Parser directly can be a major pain, and many developers (like the ones at Workday) have chosen to represent the XML responses from the server as plain old java objects. You can parse each object on your own as shown in this developer guide, but if you have a large number of such classes, that becomes very tedious and time consuming. Wouldn't it be great if there was a library that could write all that parsing code for you?

## The Solution
At Workday, we developed an annotation processor that will read through your collection of annotated java classes, then, when asked to parse an XML stream, the parser will instantiate the appropriate objects and populate them, returning the complete tree represented by the XML. The following shows example XML and the classes that will be generated from the XML.

```XML
<entry title="Where is My Data File?" link="http://stackoverflow.com/questions/9439999/where-is-my-data-file">
    <author name="Bob" uri="http://stackoverflow.com/users/1128925"/>
    This is the summary of the entry.
</entry>
```

```java
@XmlElement("entry")
public class Entry {

    @XmlAttribute("title")
    public String title;
    @XmlAttribute("link")
    public String link;
    @XmlTextContent
    public String summary;
    @XmlChildElement
    public Author author;
}

@XmlElement("author")
public class Author {

    @XmlAttribute("name")
    public String name;
    @XmlAttribute("uri")
    public String uri;
}

public Entry parseEntry(InputStream inputStream) {
    XmlStreamParser parser = XmlStreamParserFactory.newXmlStreamParser();
    return (Entry) parser.parseStream(inputStream);
}
```

The parsing logic for the user amounts to little more than writing the classes and tagging each field and class with the XML tag name to be associated with it.

More in depth examples can be found in the project demo subproject.

## Requirements

For Autoparse to work with your classes, they must each have a non-private, no-argument constructor. Without this, Autoparse will not be able to create new instances of your classes, and you will therefore get a compilation error. Also, each field you want Autoparse to set must be non-private and non-final. Autoparse will give you a compilation error on a private or final field annotated with `@XmlAttribute`, `@XmlChildElement`, or `@XmlTextContent`.

Autoparse can parse attributes into primitives (e.g. boolean, int, short, char) along with their boxed counterparts, String, BigDecimal, and BigInteger. Child elements will be parsed into custom objects, the classes of which must be marked with `@XmlElement`.

## Special Constructs

### Aliases

Both the `XmlElement` and `XmlAttribute` annotations take one or more strings. This allows you associate a class multiple XML tags and a field with multiple attribute names.

**Example XML Element**

```java
@XmlElement({"author", "writer"})
public class Author { ... }
```

Autoparse will create a new Author object for each of the following XML elements.

```xml
<author name="Jack"></author>
<writer name="Jill"></writer>
```

**Example XML Attribute**

```java
@XmlElement("author")
public class Author {
    @XmlAttribute({"name", "first_name"})
    String name;
}
```

Autoparse will populate the name field of both Author objects.

```xml
<author name="Jack"></author>
<author first_name="Jill"></author>
```

### Collections of Elements

If the same tag can appear multiple times within the same element, then the field that stores those elements must be of type Collection or a subclass of Collection, and it must be initialized. Autoparse will add the new instance of the child element to this list each time it encounters the tag in the XML document.

```java
@XmlElement("page")
public class Page {

    @XmlChildElement
    List<Entry> entries = new ArrayList<>();

    @XmlChildElement
    Set<Author> authors = new HashSet<>();
}
```

```xml
<page>
    <entry title="First Post"/>
    <entry title="Second Post"/>
    <author name="Stan"/>
    <entry title="Last Post"/>
    <author name="Shirley"/>
</page>        
```

When Autoparse parses this document, it will create a Page object where the `entries` field contains Entry objects for "First Post", "Second Post", and "Last Post", while the `authors` field contains author objects for "Stan" and "Shirley".

When Autoparse populates these collections, it first creates an object for the child element based on its XML tag, and then it checks what type each field on the parent takes. When it finds a field that accepts the new object's type, it assigns that new object to the field.

So if you have one field that takes a super type of another field, it is undefined which field will have the children assigned to it. If this is a problem for you, make and issue and we'll fix it.

### Settings

An XmlParserSettings object lets you configure a particular XmlStreamParser. Several of the constructs discussed below are configured this way and examples are provided. You may construct a new settings object via the XmlParserSettingsBuilder, and use it in the `XmlStreamParserFactory.newXmlStreamParser(XmlParserSettings)` method.

### Partitions

Sometimes you may only want Autoparse to consider a subset of your custom objects when trying to parse an XML document. In this case, the XmlParserPartition annotation will help you. This annotation marks a package and should normally be used in a `package-info.java` file, like so.

```java
@XmlParserPartition
package my.very.own.partition;

import com.workday.autoparse.xml.annotation.XmlParserPartition;
```

You may configure an XmlStreamParser to use a particular set of partitions with the settings object.

```java
new XmlParserSettingsBuilder().withPartitions("my.very.own.partition").build();
```

All classes annotated with `@XmlElement` that exist in this package and its subpackages (excluding subpackages also annotated with `@XmlParserPartition`) will be included in this partition. Any classes annotated with `@XmlElement` that do not have an ancestor package annotated with `@XmlParserPartition` will be placed into a default partition.

Note that it is especially important for libraries that use Autoparse to avoid using the default partition. Due to an implementation detail, if two libraries using the default partition are included in the same project, that project will encounter a duplicate class compilation error.

### Unknown Element Handling

If Autoparse encounters an XML element tag that is not associated with any annotated class, by default, Autoparse will skip over and ignore that element. You may also configure Autoparse to throw a runtime exception if an unknown element is encountered, or to parse the element into a special custom object.

Unknown element handling is configured via the settings object.

```java
new XmlParserSettingsBuilder().withUnknownElementHandling(UnknownElementHandler.ERROR).build();
```

To parse the element into a custom object, it is recommended that you annotate a class with `@XmlElement` and then give that class to the settings object.

```java
new XmlParserSettingsBuilder().withUnknownElementClass(MyUnknownElement.class).build();
```

Anytime Autoparse encounters and XML tag it does not know about, it will create a new instance of MyUnknownElement and will try to populate the fields based on the XML.

### Handling Unexpected Children

If Autoparse encounters a child element that cannot be assigned to any field, by default it will throw a runtime exception. You can change this so that the unexpected child is discarded instead.

```java
new XmlParserSettingsBuilder().ignoreUnexpectedChildren(true).build();
```

