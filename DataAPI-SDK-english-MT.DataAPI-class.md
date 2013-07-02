The MT.DataAPI is a client class for accessing to the Movable Type DataAPI.

* [[Basic usage|DataAPI SDK english MT.DataAPI class Basic usage]]
* [[Constructor|DataAPI SDK english MT.DataAPI class Constructor]]

* Static methods<br />
  [[on|DataAPI SDK english MT.DataAPI class Static method on]] |
  [[off|DataAPI SDK english MT.DataAPI class Static method off]] |
  [[registerFormat|DataAPI SDK english MT.DataAPI class Static method registerFormat]] |
  [[registerSessionStore|DataAPI SDK english MT.DataAPI class Static method registerSessionStore]] |
  [[getDefaultFormat|DataAPI SDK english MT.DataAPI class Static method getDefaultFormat]] |
  [[getDefaultSessionStore|DataAPI SDK english MT.DataAPI class Static method getDefaultSessionStore]]

* Instance methods
    * Accessing API endpoint<br />
      [[Overview|DataAPI SDK english MT.DataAPI class Endpoint methods overview]]
        * Authentication<br />
          [[authenticate|DataAPI SDK english MT.DataAPI class Endpoint method authenticate]] |
          [[getToken|DataAPI SDK english MT.DataAPI class Endpoint method getToken]] |
          [[revokeAuthentication|DataAPI SDK english MT.DataAPI class Endpoint method revokeAuthentication]] |
          [[revokeToken|DataAPI SDK english MT.DataAPI class Endpoint method revokeToken]]
        * User<br />
          [[getUser|DataAPI SDK english MT.DataAPI class Endpoint method getUser]] |
          [[updateUser|DataAPI SDK english MT.DataAPI class Endpoint method updateUser]]
        * Blog<br />
          [[listBlogsForUser|DataAPI SDK english MT.DataAPI class Endpoint method listBlogsForUser]] |
          [[getBlog|DataAPI SDK english MT.DataAPI class Endpoint method getBlog]]
        * Entry<br />
          [[listEntries|DataAPI SDK english MT.DataAPI class Endpoint method listEntries]] |
          [[createEntry|DataAPI SDK english MT.DataAPI class Endpoint method createEntry]] |
          [[getEntry|DataAPI SDK english MT.DataAPI class Endpoint method getEntry]] |
          [[updateEntry|DataAPI SDK english MT.DataAPI class Endpoint method updateEntry]] |
          [[deleteEntry|DataAPI SDK english MT.DataAPI class Endpoint method deleteEntry]]
        * Category<br />
          [[listCategories|DataAPI SDK english MT.DataAPI class Endpoint method listCategories]]
        * Comment<br />
          [[listComments|DataAPI SDK english MT.DataAPI class Endpoint method listComments]] |
          [[listCommentsForEntry|DataAPI SDK english MT.DataAPI class Endpoint method listCommentsForEntry]] |
          [[createComment|DataAPI SDK english MT.DataAPI class Endpoint method createComment]] |
          [[createReplyComment|DataAPI SDK english MT.DataAPI class Endpoint method createReplyComment]] |
          [[getComment|DataAPI SDK english MT.DataAPI class Endpoint method getComment]] |
          [[updateComment|DataAPI SDK english MT.DataAPI class Endpoint method updateComment]] |
          [[deleteComment|DataAPI SDK english MT.DataAPI class Endpoint method deleteComment]]
        * Trackback<br />
          [[listTrackbacks|DataAPI SDK english MT.DataAPI class Endpoint method listTrackbacks]] |
          [[listTrackbacksForEntry|DataAPI SDK english MT.DataAPI class Endpoint method listTrackbacksForEntry]] |
          [[getTrackback|DataAPI SDK english MT.DataAPI class Endpoint method getTrackback]] |
          [[updateTrackback|DataAPI SDK english MT.DataAPI class Endpoint method updateTrackback]] |
          [[deleteTrackback|DataAPI SDK english MT.DataAPI class Endpoint method deleteTrackback]]
        * Asset<br />
          [[uploadAsset|DataAPI SDK english MT.DataAPI class Endpoint method uploadAsset]]
        * Permission<br />
          [[listPermissionsForUser|DataAPI SDK english MT.DataAPI class Endpoint method listPermissionsForUser]]
        * Publish<br />
          [[publishEntries|DataAPI SDK english MT.DataAPI class Endpoint method publishEntries]]
        * Statistics<br />
          [[getStatsProvider|DataAPI SDK english MT.DataAPI class Endpoint method getStatsProvider]] |
          [[listStatsPageviewsForPath|DataAPI SDK english MT.DataAPI class Endpoint method listStatsPageviewsForPath]] |
          [[listStatsVisitsForPath|DataAPI SDK english MT.DataAPI class Endpoint method listStatsVisitsForPath]] |
          [[listStatsPageviewsForDate|DataAPI SDK english MT.DataAPI class Endpoint method listStatsPageviewsForDate]] |
          [[listStatsVisitsForDate|DataAPI SDK english MT.DataAPI class Endpoint method listStatsVisitsForDate]]
        * System<br />
          [[listEndpoints|DataAPI SDK english MT.DataAPI class Endpoint method listEndpoints]]
    * Manipulating DataAPI object<br />
      [[getAuthorizationUrl|DataAPI SDK english MT.DataAPI class Core method getAuthorizationUrl]] |
      [[withOptions|DataAPI SDK english MT.DataAPI class Core method withOptions]] |
      [[on|DataAPI SDK english MT.DataAPI class Core method on]] |
      [[off|DataAPI SDK english MT.DataAPI class Core method off]] |
      [[loadEndpoints|DataAPI SDK english MT.DataAPI class Core method loadEndpoints]] |
      [[generateEndpointMethods|DataAPI SDK english MT.DataAPI class Core method generateEndpointMethods]] |
      [[request|DataAPI SDK english MT.DataAPI class Core method request]] |
      [[trigger|DataAPI SDK english MT.DataAPI class Core method trigger]] |
      [[getVersion|DataAPI SDK english MT.DataAPI class Core method getVersion]] |
      [[getAppKey|DataAPI SDK english MT.DataAPI class Core method getAppKey]] |
      [[findFormat|DataAPI SDK english MT.DataAPI class Core method findFormat]] |
      [[getCurrentFormat|DataAPI SDK english MT.DataAPI class Core method getCurrentFormat]] |
      [[serializeData|DataAPI SDK english MT.DataAPI class Core method serializeData]] |
      [[unserializeData|DataAPI SDK english MT.DataAPI class Core method unserializeData]] |
      [[storeTokenData|DataAPI SDK english MT.DataAPI class Core method storeTokenData]] |
      [[getTokenData|DataAPI SDK english MT.DataAPI class Core method getTokenData]] |
      [[getCurrentSessionStore|DataAPI SDK english MT.DataAPI class Core method getCurrentSessionStore]] |
      [[saveSessionData|DataAPI SDK english MT.DataAPI class Core method saveSessionData]] |
      [[fetchSessionData|DataAPI SDK english MT.DataAPI class Core method fetchSessionData]] |
      [[removeSessionData|DataAPI SDK english MT.DataAPI class Core method removeSessionData]] |
      [[getAuthorizationHeader|DataAPI SDK english MT.DataAPI class Core method getAuthorizationHeader]] |
      [[bindEndpointParams|DataAPI SDK english MT.DataAPI class Core method bindEndpointParams]] |
      [[newXMLHttpRequest|DataAPI SDK english MT.DataAPI class Core method newXMLHttpRequest]] |
      [[sendXMLHttpRequest|DataAPI SDK english MT.DataAPI class Core method sendXMLHttpRequest]] |

* Events<br /><a id="Events"></a>
  [[initialize|DataAPI SDK english MT.DataAPI class Event initialize]] |
  [[error|DataAPI SDK english MT.DataAPI class Event error]] |
  [[authorizationRequired|DataAPI SDK english MT.DataAPI class Event authorizationRequired]]
