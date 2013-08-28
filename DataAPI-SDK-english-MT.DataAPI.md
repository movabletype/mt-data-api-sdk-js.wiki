The MT.DataAPI is a client object for accessing to the Movable Type DataAPI.

* [[Basic usage|DataAPI SDK english MT.DataAPI Basic usage]]
* [[Constructor|DataAPI SDK english MT.DataAPI Constructor]]

* Static methods<br />
  [[on|DataAPI SDK english MT.DataAPI Static method on]] |
  [[off|DataAPI SDK english MT.DataAPI Static method off]] |
  [[registerFormat|DataAPI SDK english MT.DataAPI Static method registerFormat]] |
  [[registerSessionStore|DataAPI SDK english MT.DataAPI Static method registerSessionStore]] |
  [[getDefaultFormat|DataAPI SDK english MT.DataAPI Static method getDefaultFormat]] |
  [[getDefaultSessionStore|DataAPI SDK english MT.DataAPI Static method getDefaultSessionStore]]

* Instance methods
    * Accessing API endpoint<br />
      [[Overview|DataAPI SDK english MT.DataAPI Endpoint methods overview]]
        * Authentication<br />
          [[getToken|DataAPI SDK english MT.DataAPI Endpoint method getToken]] |
          [[revokeToken|DataAPI SDK english MT.DataAPI Endpoint method revokeToken]] |
          [[revokeAuthentication|DataAPI SDK english MT.DataAPI Endpoint method revokeAuthentication]] |
          [[authenticate|DataAPI SDK english MT.DataAPI Endpoint method authenticate]] |
        * User<br />
          [[getUser|DataAPI SDK english MT.DataAPI Endpoint method getUser]] |
          [[updateUser|DataAPI SDK english MT.DataAPI Endpoint method updateUser]]
        * Blog<br />
          [[listBlogsForUser|DataAPI SDK english MT.DataAPI Endpoint method listBlogsForUser]] |
          [[getBlog|DataAPI SDK english MT.DataAPI Endpoint method getBlog]]
        * Entry<br />
          [[listEntries|DataAPI SDK english MT.DataAPI Endpoint method listEntries]] |
          [[createEntry|DataAPI SDK english MT.DataAPI Endpoint method createEntry]] |
          [[getEntry|DataAPI SDK english MT.DataAPI Endpoint method getEntry]] |
          [[updateEntry|DataAPI SDK english MT.DataAPI Endpoint method updateEntry]] |
          [[deleteEntry|DataAPI SDK english MT.DataAPI Endpoint method deleteEntry]]
        * Category<br />
          [[listCategories|DataAPI SDK english MT.DataAPI Endpoint method listCategories]]
        * Comment<br />
          [[listComments|DataAPI SDK english MT.DataAPI Endpoint method listComments]] |
          [[listCommentsForEntry|DataAPI SDK english MT.DataAPI Endpoint method listCommentsForEntry]] |
          [[createComment|DataAPI SDK english MT.DataAPI Endpoint method createComment]] |
          [[createReplyComment|DataAPI SDK english MT.DataAPI Endpoint method createReplyComment]] |
          [[getComment|DataAPI SDK english MT.DataAPI Endpoint method getComment]] |
          [[updateComment|DataAPI SDK english MT.DataAPI Endpoint method updateComment]] |
          [[deleteComment|DataAPI SDK english MT.DataAPI Endpoint method deleteComment]]
        * Trackback<br />
          [[listTrackbacks|DataAPI SDK english MT.DataAPI Endpoint method listTrackbacks]] |
          [[listTrackbacksForEntry|DataAPI SDK english MT.DataAPI Endpoint method listTrackbacksForEntry]] |
          [[getTrackback|DataAPI SDK english MT.DataAPI Endpoint method getTrackback]] |
          [[updateTrackback|DataAPI SDK english MT.DataAPI Endpoint method updateTrackback]] |
          [[deleteTrackback|DataAPI SDK english MT.DataAPI Endpoint method deleteTrackback]]
        * Asset<br />
          [[uploadAsset|DataAPI SDK english MT.DataAPI Endpoint method uploadAsset]]
        * Permission<br />
          [[listPermissionsForUser|DataAPI SDK english MT.DataAPI Endpoint method listPermissionsForUser]]
        * Publish<br />
          [[publishEntries|DataAPI SDK english MT.DataAPI Endpoint method publishEntries]]
        * Statistics<br />
          [[getStatsProvider|DataAPI SDK english MT.DataAPI Endpoint method getStatsProvider]] |
          [[listStatsPageviewsForPath|DataAPI SDK english MT.DataAPI Endpoint method listStatsPageviewsForPath]] |
          [[listStatsVisitsForPath|DataAPI SDK english MT.DataAPI Endpoint method listStatsVisitsForPath]] |
          [[listStatsPageviewsForDate|DataAPI SDK english MT.DataAPI Endpoint method listStatsPageviewsForDate]] |
          [[listStatsVisitsForDate|DataAPI SDK english MT.DataAPI Endpoint method listStatsVisitsForDate]]
        * System<br />
          [[listEndpoints|DataAPI SDK english MT.DataAPI Endpoint method listEndpoints]]
    * Manipulating DataAPI object<br />
      [[getAuthorizationUrl|DataAPI SDK english MT.DataAPI Core method getAuthorizationUrl]] |
      [[withOptions|DataAPI SDK english MT.DataAPI Core method withOptions]] |
      [[on|DataAPI SDK english MT.DataAPI Core method on]] |
      [[off|DataAPI SDK english MT.DataAPI Core method off]] |
      [[loadEndpoints|DataAPI SDK english MT.DataAPI Core method loadEndpoints]] |
      [[generateEndpointMethods|DataAPI SDK english MT.DataAPI Core method generateEndpointMethods]] |
      [[request|DataAPI SDK english MT.DataAPI Core method request]] |
      [[trigger|DataAPI SDK english MT.DataAPI Core method trigger]] |
      [[getVersion|DataAPI SDK english MT.DataAPI Core method getVersion]] |
      [[getAppKey|DataAPI SDK english MT.DataAPI Core method getAppKey]] |
      [[findFormat|DataAPI SDK english MT.DataAPI Core method findFormat]] |
      [[getCurrentFormat|DataAPI SDK english MT.DataAPI Core method getCurrentFormat]] |
      [[serializeData|DataAPI SDK english MT.DataAPI Core method serializeData]] |
      [[unserializeData|DataAPI SDK english MT.DataAPI Core method unserializeData]] |
      [[storeTokenData|DataAPI SDK english MT.DataAPI Core method storeTokenData]] |
      [[getTokenData|DataAPI SDK english MT.DataAPI Core method getTokenData]] |
      [[getCurrentSessionStore|DataAPI SDK english MT.DataAPI Core method getCurrentSessionStore]] |
      [[saveSessionData|DataAPI SDK english MT.DataAPI Core method saveSessionData]] |
      [[fetchSessionData|DataAPI SDK english MT.DataAPI Core method fetchSessionData]] |
      [[removeSessionData|DataAPI SDK english MT.DataAPI Core method removeSessionData]] |
      [[getAuthorizationHeader|DataAPI SDK english MT.DataAPI Core method getAuthorizationHeader]] |
      [[bindEndpointParams|DataAPI SDK english MT.DataAPI Core method bindEndpointParams]] |
      [[newXMLHttpRequest|DataAPI SDK english MT.DataAPI Core method newXMLHttpRequest]] |
      [[sendXMLHttpRequest|DataAPI SDK english MT.DataAPI Core method sendXMLHttpRequest]] |

* Events<br /><a id="Events"></a>
  [[initialize|DataAPI SDK english MT.DataAPI Event initialize]] |
  [[error|DataAPI SDK english MT.DataAPI Event error]] |
  [[authorizationRequired|DataAPI SDK english MT.DataAPI Event authorizationRequired]]

* [[Implementation notes|DataAPI SDK english MT.DataAPI Implementation notes]]