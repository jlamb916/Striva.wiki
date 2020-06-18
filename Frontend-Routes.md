Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `main component here`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `ActivitiesIndex`
     * `ActivityIndexItem`
        * `CommentIndex`
          * `CommentIndexItem`
  * `ProfileComponent`
     * `StatCount`
     * `LatestActivity`
* `/users/:userId`
  * `ProfileComponent`
  * `RecentActivity`
    * `TotalActivities`
    * `Calendar`
    * `SportActivities`
  * `Overview`
    * `ActivityIndex`
      * `ActivityIndexItem`
      * `Map`
         * `CommentIndex`
           * `CommentIndexItem`
    * `FollowingIndex`
      * `FollowingIndexItem`
  * `SocialStats`
    * `FollowerCount`
    * `FollowingCount`
  * `Stats`
    * `RecentActivities`
    * `AllTimePRs`
* `/Activities/new`
  * `ActivityForm`
* `/Activities/:activityId`
  * `ActivityShow`
    * `ActivityIndex`
      * `ActivityIndexItem`
  * `Routes`
    * `Split`
    * `Map`
* `/Activities/:activityId/edit`
  * `ActivityForm`