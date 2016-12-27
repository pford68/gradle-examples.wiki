# Enough Groovy to be dangerous

## Writing to Files

## XML
### Reading XML From Strings

```groovy
def String books = '''
    <response version-api="2.0">
        <value>
            <books>
                <book available="20" id="1">
                    <title>Don Xijote</title>
                    <author id="1">Manuel De Cervantes</author>
                </book>
                <book available="14" id="2">
                    <title>Catcher in the Rye</title>
                   <author id="2">JD Salinger</author>
               </book>
               <book available="13" id="3">
                   <title>Alice in Wonderland</title>
                   <author id="3">Lewis Carroll</author>
               </book>
               <book available="5" id="4">
                   <title>Don Xijote</title>
                   <author id="4">Manuel De Cervantes</author>
               </book>
           </books>
       </value>
    </response>
'''

def response = new XmlSlurper().parseText(books)
def authorResult = response.value.books.book[0].author

assert authorResult.text() == 'Manuel De Cervantes'
```

### Reading XML From Files

### Writing XML to Strings

### Writing XML to Files

## References
* http://groovy-lang.org/processing-xml.html
* http://stackoverflow.com/questions/2245641/load-modify-and-write-an-xml-document-in-groovy
* http://stackoverflow.com/questions/7201111/really-deleting-nodes-in-xmlparser-object-groovy