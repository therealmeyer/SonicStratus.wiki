## Functional Hierarchy
* Root
  - App
    - NavBar
    - Main Component
    - Media Player
## Landing page
*     /
[[images/Home.png]]
## Login Form
### Components
`state: errors`
  - FormContainer
    - Form
### Route
*     /login
[[images/Sign In.png]]
## Sign Up Form
### Components
`state: errors`
  - FormContainer
    - Form
### Route
*     /signup
[[images/Create account.png]]
## User home Page
* NavBar
`state : currentUser`
  - HomeLink
  - CollectionLink
  - Search Bar Dropdown
  - TryProLink
  - Upload Link
  - User Dropdown
    - User Dropdown List
  - NotificationsLink 
  - MessagesLink
  - MiscLink
* Main Component
`state: entities: tracks`
  - Main Section
    - SongIndex Container
      - SongIndex
        - SongsIndexItem
          - Waveform Component
  - SideBar Container
    - SidebarList
    - SidebarList Item
* Media Player Component
`state: currentTrack`
  - buttons ul 
  - progress bar 
  - media info
*     /users/stream
[[images/User home page.png]]
## User Show Page
*     /users/:userId
* Main Component
`state: currentUser, tracks`
 - User component 
   - User header
   - User track List Container
   - User track list 
     - User track List item
       - Waveform Component
 - Sidebar
   - Suggested Tracks List Container
   - Suggested Track List
   - Suggested Track List Item
[[images/User showpage.png]]
## Search Drop Down
 - Search Bar Dropdown
    - SearchIndexContainer
      - SearchIndex
        - SearchIndex Item
[[images/Search dropdown.png]]
## User Drop Down
[[images/User dropdown.png]]
## Track Show page
* Main Component
`state: tracks, comments`
 - Song Info Component
   - Waveform Component
 - Comment Form Component
 - Comment List Container
   - Comment List Component
     - Comment List Item
*     /tracks/:trackId
[[images/Track Show Page.png]]
## Create Track Page
`state: errors`
* Upload Form Container
  - Upload/Update Form Component
*     /tracks/new
[[images/Create page.png]]
## Update Song Page
`state: track, errors`

* Update Form Container
  - Upload/Update Form Component
*     /tracks/:trackId/edit
[[images/Update Page.png]]

