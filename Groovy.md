# Enough Groovy to be dangerous

## Default Imports
The following packages are automatically imported by Groovy, so you don't have to import them:

```
import java.lang.*
import java.util.*
import java.io.*
import java.net.*
import groovy.lang.*
import groovy.util.*
import java.math.BigInteger
import java.math.BigDecimal
```

## Writing to Files

## XML
For reading XML, use either `groovy.util.XmlParser` or `groovy.util.XmlSlurper`.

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

```groovy
import groovy.xml.MarkupBuilder

def writer = new StringWriter()
def xml = new MarkupBuilder(writer) 

xml.records() { 
    car(name:'HSV Maloo', make:'Holden', year:2006) {
        country('Australia')
        record(type:'speed', 'Production Pickup Truck with speed of 271kph')
    }
    car(name:'Royale', make:'Bugatti', year:1931) {
        country('France')
        record(type:'price', 'Most Valuable Car at $15 million')
    }
}

def records = new XmlSlurper().parseText(writer.toString()) 

println records.car.first()["@name"]
```

### Writing XML to Files

## References
* http://groovy-lang.org/structure.html
* http://groovy-lang.org/processing-xml.html
* http://stackoverflow.com/questions/2245641/load-modify-and-write-an-xml-document-in-groovy
* http://stackoverflow.com/questions/7201111/really-deleting-nodes-in-xmlparser-object-groovy