### 1/6

***

#### Single Session Form vs. Multiple Forms
* Made design decision to implement single SessionForm preso component connected to 2 containers SigninContainer and SignupContainer. 
* Pro: By using a single presentational component, I can reduce duplicative code to create + export form component + render form contents.  
* Con: Signin form differs slightly from Signup, as it accepting either `username` or `email address` in combo with `password` as credentials. So some custom logic is needed to handle User sign in inputs. HandleSubmit form and update need to account for either user inputting email OR username into the same field
* Workarounds: 
  * Went with presentational component + custom logic to handle differing inputs
  * Added `email_or_user` key to local state which is rendered by the form.
  * Added some custom logic to `update` function allowing both `email_or_user` keys, plus either the relevant `username` or `email` keys to update if the user inputs an email. Used regex to match email. 
