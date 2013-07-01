The MT.DataAPI is a client class for accessing to the Movable Type DataAPI.

* [[Basic usage|DataAPI SDK english MT.DataAPI class Basic usage]]
* [[Constructor|DataAPI SDK english MT.DataAPI class Constructor]]
* Static methods
    * [[on|DataAPI SDK english MT.DataAPI class Static method on]]
    * [[off|DataAPI SDK english MT.DataAPI class Static method off]]
    * [[registerFormat|DataAPI SDK english MT.DataAPI class Static method registerFormat]]
    * [[registerSessionStore|DataAPI SDK english MT.DataAPI class Static method registerSessionStore]]
    * [[getDefaultFormat|DataAPI SDK english MT.DataAPI class Static method getDefaultFormat]]
    * [[getDefaultSessionStore|DataAPI SDK english MT.DataAPI class Static method getDefaultSessionStore]]

* Instance methods
    * Core
        * [[getAuthorizationUrl|DataAPI SDK english MT.DataAPI class Core method getAuthorizationUrl]]
        * [[getVersion|DataAPI SDK english MT.DataAPI class Core method getVersion]]
        * [[getAppKey|DataAPI SDK english MT.DataAPI class Core method getAppKey]]
        * [[findFormat|DataAPI SDK english MT.DataAPI class Core method findFormat]]
        * [[getCurrentFormat|DataAPI SDK english MT.DataAPI class Core method getCurrentFormat]]
        * [[serializeData|DataAPI SDK english MT.DataAPI class Core method serializeData]]
        * [[unserializeData|DataAPI SDK english MT.DataAPI class Core method unserializeData]]
        * [[getCurrentSessionStore|DataAPI SDK english MT.DataAPI class Core method getCurrentSessionStore]]
        * [[saveSessionData|DataAPI SDK english MT.DataAPI class Core method saveSessionData]]
        * [[fetchSessionData|DataAPI SDK english MT.DataAPI class Core method fetchSessionData]]
        * [[removeSessionData|DataAPI SDK english MT.DataAPI class Core method removeSessionData]]
        * [[storeTokenData|DataAPI SDK english MT.DataAPI class Core method storeTokenData]]
        * [[getTokenData|DataAPI SDK english MT.DataAPI class Core method getTokenData]]
        * [[getAuthorizationHeader|DataAPI SDK english MT.DataAPI class Core method getAuthorizationHeader]]
        * [[bindEndpointParams|DataAPI SDK english MT.DataAPI class Core method bindEndpointParams]]
        * [[newXMLHttpRequest|DataAPI SDK english MT.DataAPI class Core method newXMLHttpRequest]]
        * [[sendXMLHttpRequest|DataAPI SDK english MT.DataAPI class Core method sendXMLHttpRequest]]
        * [[withOptions|DataAPI SDK english MT.DataAPI class Core method withOptions]]
        * [[request|DataAPI SDK english MT.DataAPI class Core method request]]
        * [[on|DataAPI SDK english MT.DataAPI class Core method on]]
        * [[off|DataAPI SDK english MT.DataAPI class Core method off]]
        * [[trigger|DataAPI SDK english MT.DataAPI class Core method trigger]]
        * [[generateEndpointMethods|DataAPI SDK english MT.DataAPI class Core method generateEndpointMethods]]
        * [[loadEndpoints|DataAPI SDK english MT.DataAPI class Core method loadEndpoints]]
    * Endpoint
        * [[Overview|DataAPI SDK english MT.DataAPI class Endpoint methods overview]]
        * System
            * [[listEndpoints|DataAPI SDK english MT.DataAPI class Endpoint method listEndpoints]]
        * Authentication
            * [[authenticate|DataAPI SDK english MT.DataAPI class Endpoint method authenticate]]
            * [[getToken|DataAPI SDK english MT.DataAPI class Endpoint method getToken]]
            * [[revokeAuthentication|DataAPI SDK english MT.DataAPI class Endpoint method revokeAuthentication]]
            * [[revokeToken|DataAPI SDK english MT.DataAPI class Endpoint method revokeToken]]
        * User
            * [[getUser|DataAPI SDK english MT.DataAPI class Endpoint method getUser]]
            * [[updateUser|DataAPI SDK english MT.DataAPI class Endpoint method updateUser]]
        * Blog
            * [[listBlogsForUser|DataAPI SDK english MT.DataAPI class Endpoint method listBlogsForUser]]
            * [[getBlog|DataAPI SDK english MT.DataAPI class Endpoint method getBlog]]
        * Entry
            * [[listEntries|DataAPI SDK english MT.DataAPI class Endpoint method listEntries]]
            * [[createEntry|DataAPI SDK english MT.DataAPI class Endpoint method createEntry]]
            * [[getEntry|DataAPI SDK english MT.DataAPI class Endpoint method getEntry]]
            * [[updateEntry|DataAPI SDK english MT.DataAPI class Endpoint method updateEntry]]
            * [[deleteEntry|DataAPI SDK english MT.DataAPI class Endpoint method deleteEntry]]
        * Category
            * [[listCategories|DataAPI SDK english MT.DataAPI class Endpoint method listCategories]]
        * Comment
            * [[listComments|DataAPI SDK english MT.DataAPI class Endpoint method listComments]]
            * [[listCommentsForEntry|DataAPI SDK english MT.DataAPI class Endpoint method listCommentsForEntry]]
            * [[createComment|DataAPI SDK english MT.DataAPI class Endpoint method createComment]]
            * [[createReplyComment|DataAPI SDK english MT.DataAPI class Endpoint method createReplyComment]]
            * [[getComment|DataAPI SDK english MT.DataAPI class Endpoint method getComment]]
            * [[updateComment|DataAPI SDK english MT.DataAPI class Endpoint method updateComment]]
            * [[deleteComment|DataAPI SDK english MT.DataAPI class Endpoint method deleteComment]]
        * Trackback
            * [[listTrackbacks|DataAPI SDK english MT.DataAPI class Endpoint method listTrackbacks]]
            * [[listTrackbacksForEntry|DataAPI SDK english MT.DataAPI class Endpoint method listTrackbacksForEntry]]
            * [[getTrackback|DataAPI SDK english MT.DataAPI class Endpoint method getTrackback]]
            * [[updateTrackback|DataAPI SDK english MT.DataAPI class Endpoint method updateTrackback]]
            * [[deleteTrackback|DataAPI SDK english MT.DataAPI class Endpoint method deleteTrackback]]
        * Asset
            * [[uploadAsset|DataAPI SDK english MT.DataAPI class Endpoint method uploadAsset]]
        * Permission
            * [[listPermissionsForUser|DataAPI SDK english MT.DataAPI class Endpoint method listPermissionsForUser]]
        * Publish
            * [[publishEntries|DataAPI SDK english MT.DataAPI class Endpoint method publishEntries]]
        * Statistics
            * [[getStatsProvider|DataAPI SDK english MT.DataAPI class Endpoint method getStatsProvider]]
            * [[listStatsPageviewsForPath|DataAPI SDK english MT.DataAPI class Endpoint method listStatsPageviewsForPath]]
            * [[listStatsVisitsForPath|DataAPI SDK english MT.DataAPI class Endpoint method listStatsVisitsForPath]]
            * [[listStatsPageviewsForDate|DataAPI SDK english MT.DataAPI class Endpoint method listStatsPageviewsForDate]]
            * [[listStatsVisitsForDate|DataAPI SDK english MT.DataAPI class Endpoint method listStatsVisitsForDate]]
* Events
    * [[initialize|DataAPI SDK english MT.DataAPI class Event initialize]]
    * [[error|DataAPI SDK english MT.DataAPI class Event error]]
    * [[authorizationRequired|DataAPI SDK english MT.DataAPI class Event authorizationRequired]]
