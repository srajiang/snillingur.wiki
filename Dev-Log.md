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

### 1/7
***

#### CSS Woes p.1 - styling forms
* Center an absolutely positioned modal to be responsive to 1) modal width and viewport width using left: calc(50% - (put_width_of_modal)px
* A modal should not be nested inside the dark grey overlay container, as it will take the opacity value you give the overlay container. Spent 25min struggling with this until restructuring the containers in the SessionForm component solved the problem. Helpful site: [4 Reasons Your Z-Index Isn't Working](https://coder-coder.com/z-index-isnt-working/)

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