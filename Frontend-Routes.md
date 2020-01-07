Frontend components follow the following structure: 

* `Root`
  * `App`
    * `NavBar`
    * `SessionForm`
    * `ChartsIndex`
       * `ChartIndexLegend`
       * `ChartIndexItem`
    * `SongMain`
       * `SongHeader`
         * `SongAlbumDetail`
       * `SongDetail`
         * `SongTextReferent`
       * `SubmitSongForm`
    * `Annotation`
       * `AnnotationForm`
       * `AnnotationFragment`
       * `AnnotationDetail`
* `Footer`

The following routes will render components (and any subcomponents) listed under the main App component. 
* `/`
  * `NavBar`
  * `ChartsIndex`
* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/song/:songId`
  * `SongMain`
  * `Annotation`
* `/song/submit-song`
  * `SongForm`