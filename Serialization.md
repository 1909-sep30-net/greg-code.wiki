Serialization - The Pieces   _(XML specific)_
* -**data** to be serialized (e.g. Person.cs and GetInitialData() method in Program.cs)
* -a **file path** where that data is going to (e.g. var xmlFilePath = @"C:\revature\persons.xml";
* -a **method to serialize** the data and send it to the file path (e.g. SerializeXmlToFile(xmlFilePath, data);

***

The Method Uses:
* -a **serializer** (e.g. var serializer = new XmlSerializer(typeof(List<Person>));)
* -a **FileStream** (e.g.  using var fileStream = new FileStream(xmlFilePath, FileMode.Create);
* -a **Serialize function call** - (e.g. serializer.Serialize(fileStream, data); )
* -a mandatory **try catch** for potential exceptions

***

Deserialization - The Pieces   (XML specific)
* -**data** to be deserialized (e.g. the preexisting persons.xml file that was generated from our earlier serialization)
* -a **file path** where that data is coming from (e.g. var xmlFilePath = @"C:\revature\persons.xml";)
* -a **method to deserialize** the data into a variable from the file path (e.g. var data = DeserializeXmlFromFile(xmlFilePath);)

***

The Method Uses:
* -a **serializer** (e.g. var serializer = new XmlSerializer(typeof(List<Person>));)
* -a **FileStream** (e.g.  using var fileStream = new FileStream(xmlFilePath, FileMode.Open);
* -a **Deserialize** function call - (e.g. serializer.Deserialize(fileStream); )
* -a mandatory **try catch** for potential exceptions
