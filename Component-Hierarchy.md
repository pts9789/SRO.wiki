# Component Hierarchy

## General
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## Nav Bar
  + `NavBar`
    + `Components:`
      + `Session Buttons Container`
      + `Session Buttons`
        + State: `session`
  + `Show Seach`
    + `Components`
      + `ShowSearchIndexContainer`
      + `ShowSearchIndex`
        + Route: `/#/`
        + State: to be made with separate ajax request

## MainPage
### HomePage
  + `HomePage`
    + `PlaysIndexContainer & PlaysIndex`
      + Route: `/`
      + State: `show`
      + Components
        + `ShowIndexItem
          + State: `shows[:id]`
    + `MusicalsIndexContainer & MusicalsIndex`
      + Route: `/`
      + State: `Show`
      + Components
        + `ShowIndexItem
          + State: `shows[:id]`
### Plays
  + `Plays`
    + `PlaysIndexContainer & PlaysIndex`
      + Route: `/#/plays`
      + State: `Show`
      + Components
        + `ShowIndexItem
          + State: `shows[:id]`
### Musicals
  + `Musicals`
    + `MusicalsIndexContainer & MusicalsIndex`
      + Route: `/#/musicals`
      + State: `Show`
      + Components
        + `ShowIndexItem
          + State: `shows[:id]`
### Shows
  + `Shows`
    + `ShowsShowContainer & ShowsShow`
      + Route: `/#/shows/:showId`
      + State: `shows[:id]`
    + `ShowsCriticReviewsContainer & ShowsCriticReviews`
      + Route: `/#/shows/:showId`
      + State: `critic_reviews[:showId]`
    + `ShowsUserReviewsContainer & ShowsUserReviews`
      + Route: `/#/shows/:showId`
      + State: `user_reviews[:showId]`
    + `ShowsUserReviewFormContainer & ShowsUserReviewForm`
      + Route: `/#/shows/:showId`
      + State: `user_reviews[:showId], users[:id]`
### CriticReviews
  + `CriticReviews`
    + `CriticReviewsIndexContainer & CriticReviewsIndex`
      + Route: `/#/shows/:showId/critic_reviews`
      + State: `critic_reviews[:showId]`
### UserReviews
  + `UserReviews`
    + `UserReviewsIndexContainer & UserReviewsIndex`
      + Route: `/#/shows/:showId/user_reviews`
      + State: `user_reviews[:showId]`
### Session
  + `Session`
    + `SessionFormContainer & SessionForm`
      + Route: `/#/signin` and `/#/signup`
      + State: `errors`