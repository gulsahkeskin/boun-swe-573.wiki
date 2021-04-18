## Wikidata

Wikidata is a free and open knowledgebase platform that can be read and edit by people or machines. It acts as a central storage center for many different concepts like _Wikipedia_, _Wikivoyage_, _Wikisource_ and _Wiktionary_.

Wikidata is a central storage repository; that consist of **items**, **labels** and **aliases** - any number of labels depending on item.
Items are uniquely identified by `Q`, followed by a number.

It is a good resource to develop your data literacy with its beginner friendly tutorials.

## Working with Wikidata

Let's make an exemplary step-by-step query request from Wikidata's query service.

1. On the left side of the page, click on [Query Service](https://query.wikidata.org)
2. From **Examples** file, select an item that interest you.
3. Query service will automatically upload the code required to make the query you wish to know. **Execute query.**
4. Tadaa! You can now see you query results with different types of visual representations like bubble charts, image grid, maps etc.

It is also possible to write your own queries from Wikidata's query service.

```sql
SELECT ?person ?personLabel

WHERE {
  
  ?person wdt:P69 wd:Q896267.
  ?person wdt:P21 wd:Q6581072.
          
          SERVICE wikibase:label {
            bd:serviceParam wikibase:language "en".
          }

}
```

Here we make a query to find people graduated from Boğaziçi University who are female. While first `?person` filters for the _educated at_, `P69` for each subject; `P21` make a filter for the gender.

You can also combine your queries with existing example queries.






