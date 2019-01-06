Welcome to the OpenTitles wiki!

# Adding to the media definitions
To add a website to the list of media you should fork this project, edit media.json according to the template below and subsequently make a pull request. Note that you should add your suggested website under the corresponding nation ID, such as NL, US, BE, DE, FR, etc. If one is not present, please add one in accordance with [ISO 3166 alpha-2](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes).

Format:
```json
{
  "NAME": "MEDIA NAME",
  "PREFIX": "URL IN COMMON WITH ALL FEEDS",
  "SUFFIX": "SUFFIX IN COMMON WITH ALL FEEDS",
  "FEEDS": [
    "FEED NAME ONE"
    ,"FEED NAME TWO"
    ,"FEED NAME THREE"
  ],
  "ID_CONTAINER": "RSS CHILD ITEM THAT CONTAINS THE ID (USUALLY GUID)",
  "ID_MASK": "REGEX TO RETRIEVE THE ID FROM THE ID_CONTAINER",
  "MATCH_DOMAINS": ["DOMAIN ONE", "DOMAIN TWO"],
  "TITLE_QUERY": "CSS SELECTOR FOR THE TITLE ELEMENT"
}
```
  
Some notes: 
- Prefix is usually the domain followed by /feeds/ or /rss/. The API will join prefix + feed[i] + suffix to create the target for the feed parser. Suffix is usually empty, but some sites may require .xml or .rss to be suffixed.
- RSS feeds consists of `<item>`s, which describe every article. To identify an article regardless of it's title, we need an ID that persists between title changes. Since GUID is described [in the RSS standard](https://validator.w3.org/feed/docs/rss2.html#ltguidgtSubelementOfLtitemgt) as "_A string that uniquely identifies the item._", it's the most likely candidate for our ID. Most sites generally just put the link to the article here, or a shortened permalink. In any event, we need to extract the ID from this element. The API will use ID_CONTAINER to determine which child of `<item>` contains the ID and ID_MASK as regex to extract the ID from this container.
- Title element should be the closest element to the title - preferable the h1/span that contains the actual title text.
  
Example:
```JSON
{
  "NAME": "NOS",
  "PREFIX": "http://feeds.nos.nl/",
  "SUFFIX": "",
  "FEEDS": [
    "nosnieuwsbinnenland"
    ,"nosnieuwsalgemeen"
    ,"nosnieuwsbuitenland"
    ,"nosnieuwspolitiek"
    ,"nosnieuwseconomie"
    ,"nosnieuwscultuurenmedia"
    ,"nosnieuwstech"
    ,"nosnieuwskoningshuis"
    ,"nossportalgemeen"
  ],
  "ID_CONTAINER": "guid",
  "ID_MASK": "[0-9]{7}",
  "MATCH_DOMAINS": ["nos.nl", "jeugdjournaal.nl"],
  "TITLE_QUERY": ".article__title"
}
```