### 1/10
***
#### Changing a components children's state from the parent using createRef()

* ChartIndex has a child component called the ChartIndexFilter which consists of a dropdown menu. The ChartIndexFilter stores a bit of state to mark whether the dropdown is active or not.
* Found out that we can use the React create.Ref to access functions from the createFilter component to change it's state from inactive to active when the user clicks away from the element. 

### 1/9

***
#### Using react-router's `props.history` methods 
* Ran into an issue today trying to implement a small UI feature: allowing the user to click anywhere outside of the sign in / sign up modal in order to dismiss the modal. Previously I had implemented a tiny function in the SessionForm component which was called after the user demo logs in. The function looked like this. 

```
closeModal() {
    <Redirect exact to="/"></Redirect>
  }
```
* **Problem #1**: Thought it would be straightforward enough to reuse this function as a callback function `onClick` for the `session-form-overlay` div I had been using. However, in this case I was not able to render the Redirect. 
   * Workaround #1: Instead of using this function, I wrote a `dismissModal` function, which compared the event `target` against the event `currentTarget` to determine whether the user was clicking on the form or somewhere else on the page. If clicking elsewhere on the page, I ran: 
` this.props.history.goBack()`. However this presented another problem. 

* **Problem #2**: The design of my SessionForm component was such that a user first encounters the `/signin` route, and clicks a link to `signup` if they want to make a new account. So `.goBack()` from the Sign Up page actually just sends user back to the Sign In page. 
   * Workaround #2: Used `this.props.history.push(<path_name>)` to push another path to the history stack instead!
  
Now I'm left with a bit of code redundancy, as I have a `dismissModal` function as well as a `closeModal` function which essentially accomplish the same thing, but this can be dried up pretty quickly. Still a bit of a mystery as to why having a Redirect didn't work in this implementation. Noting for later: readup on React-Router <Redirect>



### 1/8
***
#### Storing Objects in ActiveRecord + Rails strong params
* Learned today that if you want to store an object with Active Record, you cannot just specify the type as "array" or "hash" in your migration. So the following does NOT work: 

```
class CreateSongs < ActiveRecord::Migration[5.2]
  def change
    create_table :songs do |t|
      t.array :my_column, null:false
      t.timestamps
    end
  end
end
```

Instead you need to store it as something like .string or .text, and inside of your model, use the serialize function. Like so: 

```
serialize :body, Array
```
* Also, if using strong params to permit params, make sure to specify the scalar value of the data you are permitting. Found this out the hard way today and consulted the [very useful documentation on Git](https://github.com/rails/strong_parameters). This worked for me: 

`params.permit(:my_column => [])` 

#### Build and test and build and test again?

* Bootstrapped various functions to the window in order to complete testing of the backend route handling for my second set of components (ChartIndex, ChartIndexItems, Song, SongDetail etc). Did this by assigning those functions to the window in my apps "entry file": 

`window.myFunkyFunction = myfunkyFunction`

* Makes me wonder about how Test-Driven-Development cycle can realistically be accomplished by an individual working on a solo project, learning a new set of tools, or even just generally operating under a time crunch. Given that about 75% of my time currently consists of figuring out "what to do". 

### 1/7
***

#### CSS Woes p.1 - styling forms
* Center an absolutely positioned modal to be responsive to 1) modal width and viewport width using left: calc(50% - (put_width_of_modal)px
* A modal should not be nested inside the dark grey overlay container, as it will take the opacity value you give the overlay container. Spent 25min struggling with this until restructuring the containers in the SessionForm component solved the problem. Helpful site: [4 Reasons Your Z-Index Isn't Working](https://coder-coder.com/z-index-isnt-working/)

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
