MT.DataAPIはMovable Type DataAPIにアクセスするためのオブジェクトです。

* [[基本的な使い方|DataAPI SDK japanese MT.DataAPI Basic usage]]
* [[コンストラクタ|DataAPI SDK japanese MT.DataAPI Constructor]]

* スタティックメソッド<br />
  [[on|DataAPI SDK japanese MT.DataAPI Static method on]] |
  [[off|DataAPI SDK japanese MT.DataAPI Static method off]] |
  [[registerFormat|DataAPI SDK japanese MT.DataAPI Static method registerFormat]] |
  [[registerSessionStore|DataAPI SDK japanese MT.DataAPI Static method registerSessionStore]] |
  [[getDefaultFormat|DataAPI SDK japanese MT.DataAPI Static method getDefaultFormat]] |
  [[getDefaultSessionStore|DataAPI SDK japanese MT.DataAPI Static method getDefaultSessionStore]]

* インスタンスメソッド
    * エンドポイントにアクセスするメソッド<br />
      [[概要|DataAPI SDK japanese MT.DataAPI Endpoint methods overview]]
        * 認証<br />
          [[getToken|DataAPI SDK japanese MT.DataAPI Endpoint method getToken]] |
          [[revokeToken|DataAPI SDK japanese MT.DataAPI Endpoint method revokeToken]] |
          [[revokeAuthentication|DataAPI SDK japanese MT.DataAPI Endpoint method revokeAuthentication]] |
          [[authenticate|DataAPI SDK japanese MT.DataAPI Endpoint method authenticate]] |
        * ユーザー<br />
          [[getUser|DataAPI SDK japanese MT.DataAPI Endpoint method getUser]] |
          [[updateUser|DataAPI SDK japanese MT.DataAPI Endpoint method updateUser]]
        * ブログ<br />
          [[listBlogsForUser|DataAPI SDK japanese MT.DataAPI Endpoint method listBlogsForUser]] |
          [[getBlog|DataAPI SDK japanese MT.DataAPI Endpoint method getBlog]]
        * ブログ記事<br />
          [[listEntries|DataAPI SDK japanese MT.DataAPI Endpoint method listEntries]] |
          [[createEntry|DataAPI SDK japanese MT.DataAPI Endpoint method createEntry]] |
          [[getEntry|DataAPI SDK japanese MT.DataAPI Endpoint method getEntry]] |
          [[updateEntry|DataAPI SDK japanese MT.DataAPI Endpoint method updateEntry]] |
          [[deleteEntry|DataAPI SDK japanese MT.DataAPI Endpoint method deleteEntry]]
        * カテゴリ<br />
          [[listCategories|DataAPI SDK japanese MT.DataAPI Endpoint method listCategories]]
        * コメント<br />
          [[listComments|DataAPI SDK japanese MT.DataAPI Endpoint method listComments]] |
          [[listCommentsForEntry|DataAPI SDK japanese MT.DataAPI Endpoint method listCommentsForEntry]] |
          [[createComment|DataAPI SDK japanese MT.DataAPI Endpoint method createComment]] |
          [[createReplyComment|DataAPI SDK japanese MT.DataAPI Endpoint method createReplyComment]] |
          [[getComment|DataAPI SDK japanese MT.DataAPI Endpoint method getComment]] |
          [[updateComment|DataAPI SDK japanese MT.DataAPI Endpoint method updateComment]] |
          [[deleteComment|DataAPI SDK japanese MT.DataAPI Endpoint method deleteComment]]
        * トラックバック<br />
          [[listTrackbacks|DataAPI SDK japanese MT.DataAPI Endpoint method listTrackbacks]] |
          [[listTrackbacksForEntry|DataAPI SDK japanese MT.DataAPI Endpoint method listTrackbacksForEntry]] |
          [[getTrackback|DataAPI SDK japanese MT.DataAPI Endpoint method getTrackback]] |
          [[updateTrackback|DataAPI SDK japanese MT.DataAPI Endpoint method updateTrackback]] |
          [[deleteTrackback|DataAPI SDK japanese MT.DataAPI Endpoint method deleteTrackback]]
        * アイテム<br />
          [[uploadAsset|DataAPI SDK japanese MT.DataAPI Endpoint method uploadAsset]]
        * 権限<br />
          [[listPermissionsForUser|DataAPI SDK japanese MT.DataAPI Endpoint method listPermissionsForUser]]
        * 再構築<br />
          [[publishEntries|DataAPI SDK japanese MT.DataAPI Endpoint method publishEntries]]
        * アクセス解析<br />
          [[getStatsProvider|DataAPI SDK japanese MT.DataAPI Endpoint method getStatsProvider]] |
          [[listStatsPageviewsForPath|DataAPI SDK japanese MT.DataAPI Endpoint method listStatsPageviewsForPath]] |
          [[listStatsVisitsForPath|DataAPI SDK japanese MT.DataAPI Endpoint method listStatsVisitsForPath]] |
          [[listStatsPageviewsForDate|DataAPI SDK japanese MT.DataAPI Endpoint method listStatsPageviewsForDate]] |
          [[listStatsVisitsForDate|DataAPI SDK japanese MT.DataAPI Endpoint method listStatsVisitsForDate]]
        * システム<br />
          [[listEndpoints|DataAPI SDK japanese MT.DataAPI Endpoint method listEndpoints]]
    * DataAPI オブジェクトを操作するメソッド<br />
      [[getAuthorizationUrl|DataAPI SDK japanese MT.DataAPI Core method getAuthorizationUrl]] |
      [[withOptions|DataAPI SDK japanese MT.DataAPI Core method withOptions]] |
      [[on|DataAPI SDK japanese MT.DataAPI Core method on]] |
      [[off|DataAPI SDK japanese MT.DataAPI Core method off]] |
      [[loadEndpoints|DataAPI SDK japanese MT.DataAPI Core method loadEndpoints]] |
      [[generateEndpointMethods|DataAPI SDK japanese MT.DataAPI Core method generateEndpointMethods]] |
      [[request|DataAPI SDK japanese MT.DataAPI Core method request]] |
      [[trigger|DataAPI SDK japanese MT.DataAPI Core method trigger]] |
      [[getVersion|DataAPI SDK japanese MT.DataAPI Core method getVersion]] |
      [[getAppKey|DataAPI SDK japanese MT.DataAPI Core method getAppKey]] |
      [[findFormat|DataAPI SDK japanese MT.DataAPI Core method findFormat]] |
      [[getCurrentFormat|DataAPI SDK japanese MT.DataAPI Core method getCurrentFormat]] |
      [[serializeData|DataAPI SDK japanese MT.DataAPI Core method serializeData]] |
      [[unserializeData|DataAPI SDK japanese MT.DataAPI Core method unserializeData]] |
      [[storeTokenData|DataAPI SDK japanese MT.DataAPI Core method storeTokenData]] |
      [[getTokenData|DataAPI SDK japanese MT.DataAPI Core method getTokenData]] |
      [[getCurrentSessionStore|DataAPI SDK japanese MT.DataAPI Core method getCurrentSessionStore]] |
      [[saveSessionData|DataAPI SDK japanese MT.DataAPI Core method saveSessionData]] |
      [[fetchSessionData|DataAPI SDK japanese MT.DataAPI Core method fetchSessionData]] |
      [[removeSessionData|DataAPI SDK japanese MT.DataAPI Core method removeSessionData]] |
      [[getAuthorizationHeader|DataAPI SDK japanese MT.DataAPI Core method getAuthorizationHeader]] |
      [[bindEndpointParams|DataAPI SDK japanese MT.DataAPI Core method bindEndpointParams]] |
      [[newXMLHttpRequest|DataAPI SDK japanese MT.DataAPI Core method newXMLHttpRequest]] |
      [[sendXMLHttpRequest|DataAPI SDK japanese MT.DataAPI Core method sendXMLHttpRequest]] |

* イベント<br /><a id="Events"></a>
  [[initialize|DataAPI SDK japanese MT.DataAPI Event initialize]] |
  [[error|DataAPI SDK japanese MT.DataAPI Event error]] |
  [[authorizationRequired|DataAPI SDK japanese MT.DataAPI Event authorizationRequired]]

* [[実装の詳細|DataAPI SDK japanese MT.DataAPI Implementation notes]]