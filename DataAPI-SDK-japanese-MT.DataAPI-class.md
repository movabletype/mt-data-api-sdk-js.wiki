MT.DataAPIはMovable Type DataAPIにアクセスするための機能を提供するクラスです。

* [[基本的な使い方|DataAPI SDK japanese MT.DataAPI class Basic usage]]
* [[コンストラクタ|DataAPI SDK japanese MT.DataAPI class Constructor]]

* スタティックメソッド<br />
  [[on|DataAPI SDK japanese MT.DataAPI class Static method on]] |
  [[off|DataAPI SDK japanese MT.DataAPI class Static method off]] |
  [[registerFormat|DataAPI SDK japanese MT.DataAPI class Static method registerFormat]] |
  [[registerSessionStore|DataAPI SDK japanese MT.DataAPI class Static method registerSessionStore]] |
  [[getDefaultFormat|DataAPI SDK japanese MT.DataAPI class Static method getDefaultFormat]] |
  [[getDefaultSessionStore|DataAPI SDK japanese MT.DataAPI class Static method getDefaultSessionStore]]

* インスタンスメソッド
    * エンドポイントにアクセスするメソッド<br />
      [[概要|DataAPI SDK japanese MT.DataAPI class Endpoint methods overview]]
        * 認証<br />
          [[authenticate|DataAPI SDK japanese MT.DataAPI class Endpoint method authenticate]] |
          [[getToken|DataAPI SDK japanese MT.DataAPI class Endpoint method getToken]] |
          [[revokeAuthentication|DataAPI SDK japanese MT.DataAPI class Endpoint method revokeAuthentication]] |
          [[revokeToken|DataAPI SDK japanese MT.DataAPI class Endpoint method revokeToken]]
        * ユーザー<br />
          [[getUser|DataAPI SDK japanese MT.DataAPI class Endpoint method getUser]] |
          [[updateUser|DataAPI SDK japanese MT.DataAPI class Endpoint method updateUser]]
        * ブログ<br />
          [[listBlogsForUser|DataAPI SDK japanese MT.DataAPI class Endpoint method listBlogsForUser]] |
          [[getBlog|DataAPI SDK japanese MT.DataAPI class Endpoint method getBlog]]
        * ブログ記事<br />
          [[listEntries|DataAPI SDK japanese MT.DataAPI class Endpoint method listEntries]] |
          [[createEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method createEntry]] |
          [[getEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method getEntry]] |
          [[updateEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method updateEntry]] |
          [[deleteEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method deleteEntry]]
        * カテゴリ<br />
          [[listCategories|DataAPI SDK japanese MT.DataAPI class Endpoint method listCategories]]
        * コメント<br />
          [[listComments|DataAPI SDK japanese MT.DataAPI class Endpoint method listComments]] |
          [[listCommentsForEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method listCommentsForEntry]] |
          [[createComment|DataAPI SDK japanese MT.DataAPI class Endpoint method createComment]] |
          [[createReplyComment|DataAPI SDK japanese MT.DataAPI class Endpoint method createReplyComment]] |
          [[getComment|DataAPI SDK japanese MT.DataAPI class Endpoint method getComment]] |
          [[updateComment|DataAPI SDK japanese MT.DataAPI class Endpoint method updateComment]] |
          [[deleteComment|DataAPI SDK japanese MT.DataAPI class Endpoint method deleteComment]]
        * トラックバック<br />
          [[listTrackbacks|DataAPI SDK japanese MT.DataAPI class Endpoint method listTrackbacks]] |
          [[listTrackbacksForEntry|DataAPI SDK japanese MT.DataAPI class Endpoint method listTrackbacksForEntry]] |
          [[getTrackback|DataAPI SDK japanese MT.DataAPI class Endpoint method getTrackback]] |
          [[updateTrackback|DataAPI SDK japanese MT.DataAPI class Endpoint method updateTrackback]] |
          [[deleteTrackback|DataAPI SDK japanese MT.DataAPI class Endpoint method deleteTrackback]]
        * アイテム<br />
          [[uploadAsset|DataAPI SDK japanese MT.DataAPI class Endpoint method uploadAsset]]
        * 権限<br />
          [[listPermissionsForUser|DataAPI SDK japanese MT.DataAPI class Endpoint method listPermissionsForUser]]
        * 再構築<br />
          [[publishEntries|DataAPI SDK japanese MT.DataAPI class Endpoint method publishEntries]]
        * アクセス解析<br />
          [[getStatsProvider|DataAPI SDK japanese MT.DataAPI class Endpoint method getStatsProvider]] |
          [[listStatsPageviewsForPath|DataAPI SDK japanese MT.DataAPI class Endpoint method listStatsPageviewsForPath]] |
          [[listStatsVisitsForPath|DataAPI SDK japanese MT.DataAPI class Endpoint method listStatsVisitsForPath]] |
          [[listStatsPageviewsForDate|DataAPI SDK japanese MT.DataAPI class Endpoint method listStatsPageviewsForDate]] |
          [[listStatsVisitsForDate|DataAPI SDK japanese MT.DataAPI class Endpoint method listStatsVisitsForDate]]
        * システム<br />
          [[listEndpoints|DataAPI SDK japanese MT.DataAPI class Endpoint method listEndpoints]]
    * DataAPI オブジェクトを操作するメソッド<br />
      [[getAuthorizationUrl|DataAPI SDK japanese MT.DataAPI class Core method getAuthorizationUrl]] |
      [[withOptions|DataAPI SDK japanese MT.DataAPI class Core method withOptions]] |
      [[on|DataAPI SDK japanese MT.DataAPI class Core method on]] |
      [[off|DataAPI SDK japanese MT.DataAPI class Core method off]] |
      [[loadEndpoints|DataAPI SDK japanese MT.DataAPI class Core method loadEndpoints]] |
      [[generateEndpointMethods|DataAPI SDK japanese MT.DataAPI class Core method generateEndpointMethods]] |
      [[request|DataAPI SDK japanese MT.DataAPI class Core method request]] |
      [[trigger|DataAPI SDK japanese MT.DataAPI class Core method trigger]] |
      [[getVersion|DataAPI SDK japanese MT.DataAPI class Core method getVersion]] |
      [[getAppKey|DataAPI SDK japanese MT.DataAPI class Core method getAppKey]] |
      [[findFormat|DataAPI SDK japanese MT.DataAPI class Core method findFormat]] |
      [[getCurrentFormat|DataAPI SDK japanese MT.DataAPI class Core method getCurrentFormat]] |
      [[serializeData|DataAPI SDK japanese MT.DataAPI class Core method serializeData]] |
      [[unserializeData|DataAPI SDK japanese MT.DataAPI class Core method unserializeData]] |
      [[storeTokenData|DataAPI SDK japanese MT.DataAPI class Core method storeTokenData]] |
      [[getTokenData|DataAPI SDK japanese MT.DataAPI class Core method getTokenData]] |
      [[getCurrentSessionStore|DataAPI SDK japanese MT.DataAPI class Core method getCurrentSessionStore]] |
      [[saveSessionData|DataAPI SDK japanese MT.DataAPI class Core method saveSessionData]] |
      [[fetchSessionData|DataAPI SDK japanese MT.DataAPI class Core method fetchSessionData]] |
      [[removeSessionData|DataAPI SDK japanese MT.DataAPI class Core method removeSessionData]] |
      [[getAuthorizationHeader|DataAPI SDK japanese MT.DataAPI class Core method getAuthorizationHeader]] |
      [[bindEndpointParams|DataAPI SDK japanese MT.DataAPI class Core method bindEndpointParams]] |
      [[newXMLHttpRequest|DataAPI SDK japanese MT.DataAPI class Core method newXMLHttpRequest]] |
      [[sendXMLHttpRequest|DataAPI SDK japanese MT.DataAPI class Core method sendXMLHttpRequest]] |

* イベント<br /><a id="Events"></a>
  [[initialize|DataAPI SDK japanese MT.DataAPI class Event initialize]] |
  [[error|DataAPI SDK japanese MT.DataAPI class Event error]] |
  [[authorizationRequired|DataAPI SDK japanese MT.DataAPI class Event authorizationRequired]]
