# Human Ecosystem API

1. [Introduction](#introduction)
    1. [Limit](#limit)
    2. [Language](#language)
    3. [Geographic Coordinates](#coordinates)
    4. [Emotions](#emotions)
2. [API Endpoints](#apiendpoints)

## <a name="introduction"></a>Introduction

When you install Human Ecosystems, you don't only install a data capture, analysis and visualisation environment, you also install a system which makes available an API which provides the data you captured in open formats which can be integrated in other applications, services, research, art projects, to publish open data and more.

Human Ecosystems provides several API endpoints each with JSON output.

To access the API you call a specific URL, which is composed through the root directory of your install plus the API endpoint name.

For example, if I installed my Human Ecosystems on a webserver at IP address 192.19.1.12, at the directory 'HEv3', the API endpoint 'getRelations' would be invoked as:

    http://192.19.1.12/HEv3/api/getrelations

Each endpoint has a series of parameters, which are passed on the URL string.

For example, one of such parameters is __researches__.

Data collection processes in Human Ecosystems are organised in __researches__. Each research is a collection of __research elements__ each of which can focus on a series of keywords, hashtags, social networking users, Facebook pages etcetera.

Each research is on the Human Ecosystem database with a certain ID (identificator). For example, I might have researches with ID 35 and 36.

To call the previous API endpoint to get data coming from both researches, for example, I would do:

    http://192.19.1.12/HEv3/api/getrelations?researches=35,36

This feature allows to extract data from one or more researches at a time. If you think about it it's very convenient, as one may setup a series of different researches, each from a different perspective, for example, and combine them in different ways to see what results come up.

Common parameters are also __limit__ and __language__. Unless otherwise noted, all API endpoints accept __limit__ and __language__ parameters.

#### <a name="limit"></a>Limit

**Limit**, as the name implies, is used to limit the number of results returned. This is done because working with big datasets it can be convenient to establish boundaries about the volume of data which your application can handle. For example, in my API URL I could specify __limit=20__, to effectively limit the number of __elements__ handled by the routine to 20.

__20 of what?__ It depends. Depending on the API it can be content elements, relations, hashtags or some other thing. Just don't expect that if you say __limit=20__ you'll get 20 results back. The limit is the limit of the elements from which the data comes from: if the data you are trying to access are __messages__, then 20 of these messages will be analysed and if this analysis generates 216 hashtags you'll get 216 elements back in the output.

If we __limit__, which elements will be returned? The most recent, so that you can track changes. If you don't __limit__ all available content will be returned (and prepare to receive a big JSON output, __or even to crash your machine: **it is always better to limit and to work on the database for large volume operations**__).

### <a name="language"></a>Language

Language determines, if it makes sense, the language of the content you want to work with. If it's english specify __en__, if it's italian specify __it__, french __fr__ and so on. You can find the full list of [ISO Code Languages HERE](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

This does not mean that you will only get (or work on) content in that language: language is evaluated in a __best effort__ strategy.

Consider this message: __":) LOL BRB"__

In which language is it? We can't know without a context. And these and other types of considerations happen all the time. Human Ecosystems makes multiple types of assumptions to gain understandings about the language used in the messages, but it's not always right.

And, in many cases, no language can be determined. In this case Human Ecosystems uses the __XXX__ value: it means __"no language can be determined"__. When you specify languages in your researches try to experiment both with and without language, to see what changes, and work on the conditions of your data capture process to ensure that you're capturing the right data.

### <a name="coordinates"></a>Geographic Coordinates

**Latutude** and **Longitude**, provided in the fields __(lat,lng)__. This is how Human Ecosystem handles geographic coordinates.

In some cases, geographic context cannot be determined. In these cases the value **-999** is provided for both latitude and longitude. If you see this value you know it's not valid.

## <a name="emotions"></a>Emotions

Human Ecosystems performs various forms of natural language analysis to classify emotions according to the [**Circumplex Model of Affect**](https://www2.bc.edu/~russeljm/publications/Russell1980.pdf) scheme. In this scheme, emotions can be classified according to a multidimensional value space with many dimensions/axes.

The most important dimensions are **Pleasure/Comfort** and **Energy/Arousal**. Each emotion can be interpreted as a couple of (Pleasure,Energy) values, which can be interpreted as a point in a bidimensional reference system.

With each content coming from Human Ecosystems you'll find such parameters, named **comfort** and **energy**. When you find them in your results, it means that that content was interpreted to represent that emotional state.

Areas in the Comfort/Energy plane can be associated to different emotions such as love, hate, confusion, anxiety, stress etcetera. You can find many sources of information about that.


## <a name="apiendpoints"></a>API Endpoints


- [getRelations](#getRelations)
- [getWordNetwork](#getWordNetwork)
- [getEmotions](#getEmotions)
- [getTimeline](#getTimeline)
- [getEmotionsTimeline](#getEmotionsTimeline)
- [getWordCloud](#getWordCloud)
- [getEnergyComfortDistribution](#getEnergyComfortDistribution)
- [getGeoPoints](#getGeoPoints)
- [getGeoEmotionPoints](#getGeoEmotionPoints)
- [getHashtagNetwork](#getHashtagNetwork)
- [getHashtagCloud](#getHashtagCloud)
- [getSentiment](#getSentiment)
- [getContentMatch](#getContentMatch)
- [getImages](#getImages)
- [getEmotionalBoundariesSeries](#getEmotionalBoundariesSeries)
- [getMultipleMentionsSeries](#getMultipleMentionsSeries)
- [getEmotionallyWeightedKeywordSeries](#getEmotionallyWeightedKeywordSeries)
- [getMultipleKeywordsTimeline](#getMultipleKeywordsTimeline)
- [getDesireTimeline](#getDesireTimeline)
- [getStatistics](#getStatistics)
- [getSentimentSeries](#getSentimentSeries)
- [getEmotionsSeries](#getEmotionsSeries)
- [getActivity](#getActivity)
- [getTopUsers](#getTopUsers)
- [getKeywordSeries](#getKeywordSeries)
- [getMessagesForTagAndDate](#getMessagesForTagAndDate)
- [getTopicTimeSeries](#getTopicTimeSeries)
- [getPostsPerUserID](#getPostsPerUserID)
- [getTopSubjects](#getTopSubjects)
- [getMultipleSubjects](#getMultipleSubjects)
- [getSubjectsForGroups](#getSubjectsForGroups)
- [getMultipleKeywordStatistics](#getMultipleKeywordStatistics)
- [getStatisticsOnResearches](#getStatisticsOnResearches)
- [getSingleHashtagStatistics](#getSingleHashtagStatistics)
- [getSingleHashtagNetwork](#getSingleHashtagNetwork)
- [getMessagesFromTimeAgo](#getMessagesFromTimeAgo)
- [getLanguageStatistics](#getLanguageStatistics)
- [getTagsFromToDate](#getTagsFromToDate)


### <a name="getRelations"></a>getRelations

Format:

    api/getRelations?researches=[comma separated value researches list]&limit=[number of relations]&sensibility=[min weight]

Get the relations defined among the subjects of the collected data. It's a nodes/links graph, provided in JSON format.

The __sensibility__ parameter gets only the relations with the specified minimum weight, to limit the number of returned nodes (for example useful in visualizations).

Each node has [id,nick,pu] elements, mapping respectively the subject id, the nickname and the profile url (__pu__, as in profile url).
Each link has [id,source,target,weight] elements, mapping respectively the id of the relation, the source and target nicknames and the weight of the relation.



### <a name="getWordNetwork"></a>getWordNetwork

Format:

    api/getWordNetwork?researches=[comma separated value researches list]&limit=[number of messages]

Get the relations defined among the words of the selected researches. It's a nodes/links graph, provided in JSON format.

Each node has [id,word,weight,comfort,energy] elements, mapping respectively the word id, the word and the weight in the context of the relation, and the comfort and energy of the word in this context.
Each link has [id,source,target,sourceid,targetid,weight] elements, mapping respectively the id of the relation, the source and target words in text and id format and the weight of the relation.


### <a name="getEmotions"></a>getEmotions

Format:

    api/getEmotions?researches=[comma separated value researches list]

Get the number of emotional expressions found in the selected research, divided per single emotion.

Returns an array of JSON objects each with [label,value]: the label of the emotion (anxiety, anger, confidence...) and the number of times it appeared in the research.


### <a name="getTimeline"></a>getTimeline

Format:

    api/getTimeline?researches=[comma separated value researches list]

Get the time series of how many contents have been expressed each day.The dates are provided in ascending order, but may not be consecutive: if a certain day no content was produced the relative date will not appear.

Returns an array of JSON objects each with [date,close], the date (expressed in __dd-mm-yyyy__ format) and the number contents expressed on that day.

### <a name="getEmotionsTimeline"></a>getEmotionsTimeline

Format:

    api/getEmotionsTimeline?researches=[comma separated value researches list]&limit=[number of messages]

Gets the time series of how many contents have been expressed each day, classified per emotion. The same considerations of __getTimeline__ apply.

Returns an array of JSON objects of the type:

    "emotion_name": [
        {
            "date": "dd-mm-yyyy",
            "close": number
        },
        ... other objects...
    ]

In which __emotion_name__ is the label for the emotion and the [date,close] object is the same as in __getTimeline__.

### <a name="getWordCloud"></a>getWordCloud

Format:

    api/getWordCloud?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO code of language]

Get the word recurrencies for the selected researches. __Limit__ operates on the number of messages: saying __limit=20__ means "get word recurrencies for the latest 20 captured messages.

Returns a JSON array of [name,value], in which __name__ is the word and __value__ is the number of times it appears in the research.


### <a name="getEnergyComfortDistribution"></a>getEnergyComfortDistribution

Format:

    api/getEnergyComfortDistribution?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO code of language]

Get the Energy/Comfort distribution for the selected researches, according to the classification using the __Circumplex Model of Affect__. Great for scatter plots, for example.

Returns an array of JSON objects of the type [comfort,energy,c] in which __comfort__ and __energy__ are th distinct values found in the researches and _c_ is the number of times they appear in them.

For example you may use these values to create a [scatterplot](https://en.wikipedia.org/wiki/Scatter_plot) in which you use __(comfort,energy)__ as coordinates and _c_ to control the size the circles or to change their color. 

### <a name="getGeoPoints"></a>getGeoPoints

Format:

    api/getGeoPoints?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO code of language]&search=[filter by LIKE string, without wildcards, a %STRING% wild is added]

Get the geographical distribution of the content in the researches for which it has been possible to obtain the geographical context, under the form of weighted coordinate points.

If provided, __limit__ and __language__ select, respectively, the number of latest georeferenced messages on which to operate and their language. Saying __"&limit=20&language=it"__ means "get the most recent georeferenced messages in italian".

Returns an array of JSON objects of the form [lat,lng,c] where __(lat,lng)__ are the coordinates of a point in __[WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System)__ coordinate system and __c__ is the number of contents produced in that place.

### <a name="getGeoEmotionPoints"></a>getGeoEmotionPoints

Format:

    api/getGeoEmotionPoints?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO code of language]&search=[filter by LIKE string, without wildcards, a %STRING% wild is added]

The same as in __getGeoPoints__, but for emotions. Returns the geographic distribution of the researches, classified per emotion.

Returns an array of JSON objects of the form:
    "emotion_name": [
        {
            "c": number,
            "lat": latitude,
            "lng": longitude
        },
        ... other objects...
    ]

### <a name="getHashtagNetwork"></a>getHashtagNetwork

Format:

    api/getHashtagNetwork?researches=[comma separated value researches list]&limit=[number of messages]

Gets the __hashtag__ network for the researches, showing which hashtags appear in it and how they are related with each other.

As all the other network graph related endpoints, it returns a [node,links] network description in JSON format in which a top-level __node__ property of the returned results object describes the nodes of the network (the hashtags, in this case), and the __links__ property describes the relations among them.

The returned JSON format is as follows:

    {
        "nodes": [
            {
                "id": number,
                "label": "name of the node",
                "weight": number
            },
            ...other nodes...
        ],
        "links": [
            {
                "source": "name of node A",
                "target": "name of node B",
                "weight": number
            },
        ]
    }

### <a name="getHashtagCloud"></a>getHashtagCloud

Format:

    api/getHashtagCloud?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO Code of language]&minComfort=[number]&maxComfort=[number]&minEnergy=[number]&maxEnergy=[number]

As per __getWordCloud__, but for hashtags. Returns the recurrencies of hashtags in the selected researches.

The {minComfort, maxComfort, minEnergy, maxEnergy} parameters are optional, but if they are present all of them must be specified: they help to establish the emotional boundaries for the hashtags that we want to extract.

Returns a JSON array of [name,value], in which __name__ is the hashtag and __value__ is the number of times it appears in the research.


### <a name="getSentiment"></a>getSentiment

Format:

    api/getSentiment?researches=[comma separated value researches list]&limit=[number of messages]&language=[ISO Code of language]

The different emotional expressions can be classified and aggregated in order to describe the __[Sentiment](https://en.wikipedia.org/wiki/Sentiment_analysis)__ of a certain message. Roughly, we can collect the more positive emotional expressions, the more negative ones, and those which are tendentially neutral, count them, and have a measure of how positive/negative/neutral the expressed mood is for a certain research.


This endpoint returns a single JSON object with [positive,negative,neutral] properties, each containing how many messages of that type appear in the selected researches.


### <a name="getContentMatch"></a>getContentMatch

Format:

    api/getContentMatch?researches=[comma separated value researches list]&limit=[number of results]&language=[ISO Code of language]&q=[query]

It allows searching for content __within__ your researches.

The ___q__ parameter allows to specify a word pattern, such as in the [SQL Like operator](http://www.w3schools.com/sql/sql_like.asp). For example, you can specify __" ?utomob%"__ for the __q__ parameter, to search for something which starts with a space, then has a single character (the __?__) and then has the string "utomob" and then a series of one or more other characters. This, for example, will match " automobile", " automobiles", but not "smart-automobile" (because there is not a space before the "a").

If no "?" and "%" signs are included in the __q__ parameter, the content is matched as the beginning of a word or sentence, meaning the conditions:

    % query%
    query%
    % ?query%

The endpoint returns the array of the matches under the form of JSON object with format [link,content,created_at,lat,lng,comfort,energy], in which __link__ is the link to the content, __content__ is its text, __created_at__ is the creation date in standard Unix format, __(lat,lng)__ are the geographic coordinates where they are available (and __(-999,-999)__ otherwise), and __(comfort,energy)__ are the emotional parameters of the content.


### <a name="getImages"></a>getImages

Format:

    api/getImages?researches=[comma separated value researches list]&limit=[number of results]

Gets the images related to your research.


### <a name="getEmotionalBoundariesSeries"></a>getEmotionalBoundariesSeries

Format:

    api/getEmotionalBoundariesSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&language=[ISO language code]&emotion-condition=[condition on emotions]

Gets a time series for the specified emotional condition.
Emotional condition is specified using the Energy and Comfort values, for example:

    energy>20 AND comfort<0

would represent a condition to use only the content which satisfies those values for emotions.
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getMultipleMentionsSeries"></a> getMultipleMentionsSeries

Format:

    api/getMultipleMentionsSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&mentions=[comma separated list of mentions]&weightwith=[field to use to weight the mentions]&language=[ISO code for language]

Gets a time series for the specified mentions (terms or accounts).
Mentions specified using a comma separated list of the accounts (with a '@' before them) or for a term.
The 'weightwith' parameter is optional and allows specifying a numeric field to be used to weight the mentions (for example you might want to use number of retweets to weight them, so that you can get a sense of how relevant it has been).
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getEmotionallyWeightedKeywordSeries"></a> getEmotionallyWeightedKeywordSeries

Format:

    api/getEmotionallyWeightedKeywordSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&keyword=[single keyword specification]&language=[ISO code for language]

Gets a time series for the specified mention (of a single keyword), weighted (multiplied) for its comfort and energy (so that you get, for example, negative values for negative mentions).
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getMultipleKeywordsTimeline"></a> getMultipleKeywordsTimeline

Format:

    api/getMultipleKeywordsTimeline?researches=[comma separated value researches list]&mode=[day|week|month|all]&keywords=[comma separated list of keywords]

Gets a time series for the specified mention of multiple keywords (specified in the keywords parameter). Multiple values are used in OR (so keyword1 OR keyword2 OR ... keywordN must be present).
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getDesireTimeline"></a> getDesireTimeline

Format:

    api/getDesireTimeline?researches=[comma separated value researches list]&mode=[day|week|month|all]

Gets a time series for those contents emotionally expressing a sense of desire (a combination of energy/comfort values which express desire).
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getStatistics"></a> getStatistics

Format:

    api/getStatistics?researches=[comma separated value researches list]&mode=[day|week|month|all]

Gets simple statistics for the researches (number of contents and number of users collected through the researches).
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getSentimentSeries"></a> getSentimentSeries

Format:

    api/getSentimentSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&sentiment=[positive|neutral|negative]

Gets a time series for those contents which express a certain sentiment specified by the 'sentiment' parameter, with values 'positive', 'neutral' or 'negative'.
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getEmotionsSeries"></a> getEmotionsSeries

Format:

    api/getEmotionsSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&emotion=[one of the emotions defined in the Emotions database table]

Gets a time series for those contents which express a certain emotion, which can be specified using one of the labels found in the Emotions table of the database.
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getActivity"></a> getActivity

Format:

    api/getActivity?researches=[comma separated value researches list]&mode=[day|week|month|all]

Gets a distribution of the number of contents generated across the 24h of the day in the specified period. Helps to visualize when users are active on a certain topic.
The mode parameter indicates whether you want to receive the distribution for the last day, week, month or the complete one.


### <a name="getTopUsers"></a> getTopUsers

Format:

    api/getTopUsers?researches=[comma separated value researches list]&mode=[day|week|month|all]&language=[ISO code of language]

Gets a list of the top users active in the specified time frame.
The 'language' parameter is optional, and allows receiving only the users for which that language has been identified.
The mode parameter indicates whether you want to receive the list for the last day, week, month or the complete one.


### <a name="getKeywordSeries"></a> getKeywordSeries

Format:

    api/getKeywordSeries?researches=[comma separated value researches list]&mode=[day|week|month|all]&keyword=[one keyword]&language=[ISO code of language]

Gets a time series for the recurrency of a certain keyword.
The 'language' optional parameter allows to specify whether you want to receive the series only for a certain language.
The mode parameter indicates whether you want to receive the time series for the last day, week, month or the complete one.


### <a name="getMessagesForTagAndDate"></a> getMessagesForTagAndDate

Format:

    api/getMessagesForTagAndDate?researches=[comma separated value researches list]&day=[day]&month=[month]&year=[year]&entity=[hashtag]

Gets the messages in a certain research or set of researches that contain the indicated hashtag and that were created on the specified date.

Returns a JSON array of message objects, composed from the fields: link, content, comfort, energy



### <a name="getTopicTimeSeries"></a> getTopicTimeSeries

Format:

    api/getTopicTimeSeries?researches=[comma separated value researches list]&gt=[number]&mode=[day|week|month|all]

Gets a time series of the topics which were generated for a certain research. This would mean the list of topics and the quantities of messages for each day which were exchanged about them in the list of researches.

The optional parameter __gt__ indicates a sensibility, through a __number__, meaning that a certain topic for a certain day would not be returned unless it had at least __number__ messages for it in that day. Useful for simplifying complex visualizations by only including the most popular topics.

The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array of objects containing the topic (__entity__ field), the number of messages (__value__ field) and the date (the __date__ field).



### <a name="getPostsPerUserID"></a> getPostsPerUserID

Format:

    api/getPostsPerUserID?researches=[comma separated value researches list]&subject_id=[number]&mode=[day|week|month|all]

Gets the posts for a certain user ID (__subject_id__) in the selected research.

The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array of objects containing the content of the message (__text__ field) and the date (the __created_at__ field).



### <a name="getTopSubjects"></a> getTopSubjects

Format:

    api/getTopSubjects?researches=[comma separated value researches list]&mode=[day|week|month|all]

Gets the top users for a certain research, ordered by their number of followers.

The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array of objects containing the the __subject_id__, the __name__, the __nick__ name, the __followers__ count, the __friends__ count, the __purl__ profile url, the __imageurl__ for the profile image, the __nposts__ for the number of posts, the __favorites__ of the number of likes/favorites received, the __shares__ received.



### <a name="getMultipleSubjects"></a> getMultipleSubjects

Format:

    api/getMultipleSubjects?researches=[comma separated value researches list]&search=[comma separated list of search terms]&mentions=[comma separated list of mentions]&groups=[JSON array]&mode=[day|week|month|all]

Performs multiple searches and aggregations. This is meant to provide a single entrypoint to follow the social dynamics of different subjects (for example for brand comparison). The idea is to pass in Input to this API endpoint all that is required to create a clusterization of the research.

The __search__ includes a comma separated value list of search terms to use as a filter for the output (include if content contains these terms).

The __mentions__ include a comma separated value list of mentions (for example __@nickname__) to use as a filter for the output (include if content mentions).

The __groups__ parameter is a JSON array which includes indications on how to do the clustering. It is a JSON array of JSON Objects composed of the fields:

- __name__, indicating the name of the cluster
- __slug__, indicating the slug of the cluster
- __search__, indicating a comma separated list of searches that describe the cluster (if the content includes, it is in the cluster)

the searches can include mentions (with the @), hashtags (with #), or wildcards (for example including % and ?, like in SQL).

For example, if I was to create clusters for music genres I could have the following groups array:

```php
var groups = [
                {
                  name: "Rock",
                  slug: "Rock",
                  search: "%rock%",
                  hue: 0.1
                },
                {
                  name: "Blues",
                  slug: "Blues",
                  search: "%blues%",
                  hue: 0.2
                },
....
];
```


The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array. The array is associative and has the following keys:

- emotions: including an array of {comfort, energy} objects, one for each content which passed the filter
- groups: the resulting clusters, including the same input JSON array and an additional __n__ field of the number of posts
- daysofweek: an array of days with keys "Mon" through "Sat" including the number of posts each day for the results of the filter
- stats: including an object of statistics with the keys __comfort-avg__ with the average comfort of the posts, __energy-avg__ with an energy average of the posts, __mentions__ with the total number of mentions, and __engagements__ with the total number of engagements, as a result of favourites and shares.


### <a name="getSubjectsForGroups"></a> getSubjectsForGroups

Format:

    api/getSubjectsForGroups?researches=[comma separated value researches list]&groups=[JSON array]&mode=[day|week|month|all]

The idea is that this endpoint checks out which subjects in the research are simultaneously interested in something.

The __groups__ parameter is a JSON array which includes indications on how to do the clustering. It is a JSON array of JSON Objects composed of the fields:

- __name__, indicating the name of the cluster
- __slug__, indicating the slug of the cluster
- __search__, indicating a comma separated list of searches that describe the cluster (if the content includes, it is in the cluster)

the searches can include mentions (with the @), hashtags (with #), or wildcards (for example including % and ?, like in SQL).


The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array of objects. each object has the following keys

- __s1id__ and __s2id__ the IDs of two users
- then as many keys as there are __name__s in the groups array, one per __name__ indicating how many times the two subjects have related on each topic


### <a name="getMultipleKeywordStatistics"></a> getMultipleKeywordStatistics

Format:

    api/getMultipleKeywordStatistics?researches=[comma separated value researches list]&keywords=[comma separated list of keywords]

Get statistics on multiple keywords at the same time, indicated in the __keywords__ parameter

The results come under the form of a JSON array of objects. each object has the following keys

- __c__ is the count for each keyword
- __comfort__ is the average comfort
- __energy__ is the average energy


### <a name="getStatisticsOnResearches"></a> getStatisticsOnResearches

Format:

    api/getMultipleKeywordStatistics?researches=[comma separated value researches list]

Get statistics on multiple researches at the same time

The results come under the form of a JSON array of objects. each object has the following keys

- __research_element_id__ is the id of the research element 
- __research_id__ is the id of the research 
- __research_name__ is the name of the research 
- __research_element__  is the content of the research element
- __research_element_type__ is the type of research
- __number__ is the number of contents 
- __num_subjects__  is the number of subjects
- __from_date__  is the minimum date
- __to_date__ is the maximum date
- __comfort__ is the average comfort
- __energy__ is the average energy


### <a name="getSingleHashtagStatistics"></a> getSingleHashtagStatistics

Format:

    api/getSingleHashtagStatistics?researches=[comma separated value researches list]&topic=[hashtag]&mode=[day|week|month|all]

Get statistics on a single hashtag, indicated in __topic__.

The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON array of objects. each object has the following keys

- __Number__ is the number of contents 
- __Comfort__ is the average comfort 
- __Energy__ is the average energy 
- __Language__  is the language (there may be multiple entries, each on a different language)



### <a name="getSingleHashtagNetwork"></a> getSingleHashtagNetwork

Format:

    api/getSingleHashtagNetwork?researches=[comma separated value researches list]&topic=[hashtag]&mode=[day|week|month|all]

Get the network (with other hashtags) on a single hashtag, indicated in __topic__.

The optional parameter __mode__ acts as in the previous endpoints, focalizing on messages generated in the last day, week, month or from the beginning.

The results come under the form of a JSON objects. The object contains the __nodes__ and __links__ JSON Arrays.

- the __nodes__ array includes objects with fields __id__, __label__, __weight__
- the __links__ array includes objects with fields __source__, __target__, __weight__ of the links




### <a name="getMessagesFromTimeAgo"></a> getMessagesFromTimeAgo

Format:

    api/getMessagesFromTimeAgo?researches=[comma separated value researches list]&number=[number]&unit=[second|minute|hour|day|week|month|year]

Get the contents for the list of researches, from earlier than __number__ __unit__ ago.

The results come under the form of an array of JSON objects. The objects contain the following fields for each content:

- __id__
- __link__
- __content__
- __created_at__
- __lat__
- __lng__
- __comfort__
- __energy__


### <a name="getLanguageStatistics"></a> getLanguageStatistics

Format:

    api/getLanguageStatistics?researches=[comma separated value researches list]&unit=[second|minute|hour|day|week|month|year]

Get statistics of how languages are used in the selected researches, from earlier than 1 __unit__ ago.

The results come under the form of an array of JSON objects. The objects contain the following fields for each content:

- __language__ (2 letter ISO code)
- __n__


### <a name="getTagsFromToDate"></a> getTagsFromToDate

Format:

    api/getTagsFromToDate?researches=[comma separated value researches list]&fromdate=[date and time in PHP format Y-m-d H:i:s]&todate=[date and time in PHP format Y-m-d H:i:s]

Get the hashtags from the specified timeframe (>=fromdate , <todate)

The results come under the form of a JSON object with a 'children' attribute containing an array of JSON objects. The objects contain the following fields for each content:

- __label__ the hashtag
- __c__ how many times it appears
- __energy__ average energy
- __comfort__ average comfort