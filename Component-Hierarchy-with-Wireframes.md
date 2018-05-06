# Bluebird Component Hierarchy

## General
+ `App`
  + `NavBar`
  + `MainPage` (all other Components are rendered inside here)
  + `Footer`

## Session Form
+ `SessionFormContainer`
  + `SessionForm`

(/images/remindur_home_page.png)
![home page](/images/remindur_home_page.png)
![session-form][/images/remindur_home_page.png)

---

## Dashboard / Profile
+ `ChirpIndexContainer` / `ProfileIndexContainer`
  + `ChirpIndex` (can be reused!)
    + `ChirpIndexItem`

![dashboard](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_dashboard_page.png)

---

## Chirp Show
+ `ChirpShowContainer`
  + `ChirpShow`

![chirp-show](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_show_chirp_page.png)

---

## Chirp Form
+ `ChirpFormContainer`
  + `ChirpForm`

![chirp-form](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_chirp_form_page.png)

---

## User Search
+ `UserSearchIndexContainer`
  + `UserSearchIndex`
    + `UserSearchIndexItem`

![user-search](https://raw.githubusercontent.com/appacademy/bluebird/master/wiki/bluebird_user_search.png)