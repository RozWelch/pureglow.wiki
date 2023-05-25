# Manual Testing
## Site Navigation
| Page Element | Action | Expected Result | Pass/Fail  |
| -- | -- | -- | -- |
| Main header      |         |      |   |
| pure glow logo      | Click       | goes to homepage   | Pass |
| Search bar      | Enter text and click the search icon | Searches the title and description for the text   | Pass |
| 'My Account' Dropdown Menu      | Click       | Opens profile dropdown   | Pass |
| 'My Account' Register link      | Click       | Opens Sign up page   | Pass |
| 'My Account' Login link      | Click       | Opens Sign in page   | Pass |
| 'My Account' Login and Register only show to logged out users |         | Opens Sign in page   | Pass |
| 'My Account' (only shown if logged in user) My Profile link  | Click       | Opens My Profile page   | Pass |
| 'My Account' (only shown if logged in superuser) Add a product  | Click       | Opens Add product page   | Pass |
| 'Wishlist' (only show if logged in user)  | Click       | Opens Wishlist page   | Pass |
| 'My Account' (only show if logged in user) Logout link      | Click       | Opens Log out page   | Pass |
| 'Shopping bag icon'| Click       | Opens Shopping bag page   | Pass |
|Mobile Header Navigation |   |   |  
| Search icon | Click | Opens search box | Pass |
| Search bar Function | Enter text and click the search icon | Searches the title and description for the text | Pass |
| 'My Account' Dropdown | Click | Opens dropdown menu | Pass |
| 'My Account' (only show if logged out) Sign Up Link | Click | Opens to Sign Up page | Pass |
| 'My Account' (only show if logged out user) Login Link | Click | Opens to login page | Pass |
| 'My Account' (only show if logged in user) Product Management | Click | Opens to Product Management page | Pass |
| 'My Account' (only show if logged in user) My profile | Click | Opens My Profile page | Pass |
| 'My Account' (only show if logged in user) My wishlist | Click | Opens wishlist page | Pass |
| 'My Account' (only show if logged in user) Logout | Click | Opens logout page | Pass |
| 'Shopping bag icon'| Click | Opens Shopping bag page | Pass |
| Main Nav |   |   |  
| 'All products' dropdown-by price | Click | Opens Products sorted by price | Pass |
| 'All products' dropdown-by category | Click | Opens Products sorted by category | Pass |
| 'All products' dropdown-all products | Click | Opens all Products | Pass |
| 'Face' dropdown-moisturiser | Click | Opens Face-moisturisers products | Pass |
| 'Face' dropdown-cleansers | Click | Opens Face-cleansers products | Pass |
| 'Face' dropdown-Masks and treatments | Click | Opens Face-masks and treatments products | Pass |
| 'Face' dropdown-all face | Click | Opens all Face products | Pass |
| 'Body' dropdown-moisturiser | Click | Opens Body-moisturisers products | Pass |
| 'Body' dropdown-Bath and Shower | Click | Opens Body-Bath and shower products | Pass |
| 'Body' dropdown-All body | Click | Opens All Body products | Pass |
| 'Organic' dropdown-face | Click | Opens Organic-face products | Pass |
| 'Organic' dropdown-body | Click | Opens Organic-body products | Pass |
| 'Organic' dropdown-all organic | Click | Opens All Organic products | Pass |
| 'How To' | Click | Opens All 'How To' Articles | Pass |
| Hamburger Menu | Responsive | Displayed when screen size is smaller size devices | Pass |
| Home Link -only on smaller size devices | Click | Redirects to home | Pass |
| Footer |   |   |  
| Social Media Icons | Click | Open correct link in new tab | Pass |
| Newsletter Email field | Insert incorrect/empty format | On submit: form won't submit | Pass |
| Newsletter Email field | Insert incorrect/empty format | Error message displayed | Pass |
| Subscribe Button | Click | Form submit | Pass |
| Subscribe Button | Click | 'Thank You for subscribing!' message displayed | Pass |
| 'Our Products' link | Click | Opens products page | Pass |
| 'Terms & Conditions' Link | Click | Opens Terms & Conditions page | Pass |
| Privacy Policy Link | Click | Open privacy policy page in new tab | Pass |
| Home page |   |   |  
| 'Shop Now' button | Click | Opens Products page | Pass |
| Animated gradient on free delivery banner |  | Displays animated gradient | Pass |
| All Auth account pages |   |   |  
| Sign Up |   |   |  
| Sign in link | Click | Redirects to sign in page | Pass |
| Email field | Inserted incorrect format | Form doesn't submit when submit button clicked  | Pass |
| Email field | Inserted incorrect format | Error message displayed | Pass |
| Email field | Inserted correct format | On submit-form submitted | Pass |
| Email field | Left empty | On submit-form not submitted | Pass |
| Email field | Duplicate email inserted | On submit-form not submitted | Pass |
| Email field | Duplicate email inserted | Error message displayed | Pass |
| Email Confirmation field | Insert different email | On submit-form not submitted | Pass |
| Email Confirmation field | Insert different email | Error message displayed | Pass |
| Username field | Left empty or incorrect format | On submit-form not submitted | Pass |
| Username field | Left empty or incorrect format | Error message displayed | Pass |
| Username field | Insert correct format | On submit-form submitted | Pass |
| Username field | Insert duplicate username | On submit-form not submitted | Pass |
| Username field | Insert duplicate username | Error message displayed | Pass |
| Password field | Insert incorrect format or length | On submit-form not submitted | Pass |
| Password field | Insert incorrect format or length | Error message displayed | Pass |
| Password field | Passwords didn't match | On submit-form not submitted | Pass |
| Password field | Passwords didn't match | Error message displayed | Pass |
| Password field | Insert correct format and password matches | On submit-form submitted | Pass |
| Sign Up button(valid form) | Click | Form submits | Pass |
| Sign Up button(valid form) | Click | Redirect to Email verification page | Pass |
| Sign Up button(valid form) | Click | Alert message - confirming email sent | Pass |
| Confirmation Email confirm link | Click | Opens confirm Email address Page | Pass |
| Confirm Button | Click | Success message - confirming new users | Pass |
| Confirm Button | Click | Redirect to sign in page | Pass |
| Log in |   |   |  
| Sign up link | Click | Redirects to sign up page | Pass |
| Username field | Left empty | On submit-form not submitted | Pass |
| Username field | Left empty | Error message displayed | Pass |
| Username field | Insert wrong username | On submit-form not submitted | Pass |
| Username field | Insert wrong username | Error message displayed | Pass |
| Password field | Left empty | On submit-form not submitted | Pass |
| Password field | Left empty | Error message displayed | Pass |
| Password field | Wrong password entered | On submit-form not submitted | Pass |
| Password field | Wrong password entered | Error message displayed | Pass |
| Login button(form valid) | Click | Form submits | Pass |
| Login button(form valid) | Click | Redirects to home page | Pass |
| Login button(form valid) | Click | Success message - confirming login | Pass |
| Forgot password link | Click | Redirects to password reset page | Pass |
| Email field | Leave empty or incorrect format | On submit-form not submitted | Pass |
| Reset password button | Click | Confirmation message - email sent | Pass |
| Password reset Email link | Click | Opens change password page | Pass |
| Change Password button | Click | Success message - confirming Password changed | Pass |
| Sign out Confirmation |   |   |  
| Sign out button | Click | Redirects to homepage | Pass |
| Sign out button | Click | Success message -confirming signed out | Pass |
| All Products page |   |   |  
| 'Sort By' selector(price/name/category) | Click | Orders products correctly | Pass |
| Product selected by a category | Displayed | Category name(s) shown under heading | Pass |
| Number of products | Displayed | Displays the correct number of products on page | Pass |
| Product Image | Hover | Changes image opacity | Pass |
| Product Card | Click | Redirects to product's details page | Pass |
| If superuser: Edit link | Click | Redirects to edit product page | Pass |
| If superuser: Delete link | Click | Opens delete confirmation page | Pass |
| Delete cancel button | Click | Redirect to Products page | Pass |
| Delete - confirm button | Click | Deletes the product | Pass |
| Delete - confirm button | Click | Success message - 'Success, your product is deleted!' | Pass |
| Products Management |   |   |  
| Add a product | Superuser only | If a user that is not signed in tries to add a product (by changing the url),they are redirected to the  sign in page | Pass |
Form Text Input (if required) | Leave blank | On Submit: Warning appears, form won't submit | Pass
Form Text Input (if required) | Just input whitespace | On Submit: Form won't submit | Pass
SKU | Duplicate Entry | On Submit: Warning appears, form won't submit | Pass
Form image select button | Click | Open device storage | Pass
Form image select button | Display | Chosen image name displayed once selected | Pass
Form image select button | Display | Default image is used if no image is selected | Pass
Cancel button | Click | Redirect to Home Decor page | Pass
Add Product button(form valid) | Click | Form submit | Pass
Add Product button(form valid) | Click | Redirect to Product detail page for new product with all information displaying correctly | Pass
Add Product button(form valid) | Click | Success message appears informing the superuser that the product has been added | Pass
  |   |   |  
  |   |   |  
Edit Product |   |   |  
Element | Action | Expected Result | Pass/Fail
Edit Product | Access | If a user tries to add a product (by changing the url) without being signed in they are redirected to the login page | Pass
Edit Product | Access | If a user tries to add a product (by changing the url) without being superuser they are redirected to a custom 403 page | Pass
Edit Product Form | Display | Form has all the fields filled out with the original content | Pass
Edit Product Form | Image Field | Thumbnail of original image is shown | Pass
Form Text Input (if required) | Leave blank | On Submit: Warning appears, form won't submit | Pass
Form Text Input (if required) | Just input whitespace | On Submit: Form won't submit | Pass
Cancel button | Click | Redirect to Home Decor page | Pass
Submit button(form valid) | Click | Form submit | Pass
Edit Product button(form valid) | Click | Redirect to Product detail page for new product with all information displaying correctly | Pass
Edit Product button(form valid) | Click | Success message appears informing the superuser that the product has been updated | Pass
  |   |   |  
Confirm Delete Product | Action | Expected Result | Pass/Fail
Delete Product | Access | If a user tries to Delete a product (by changing the url) without being signed in they are redirected to the login page | Pass
Delete Product | Access | If a user tries to Delete a product (by changing the url) without being superuser they are redirected to a custom 403 page | Pass
Confirm Delete - cancel button | Click | Redirect to home decor page | Pass
Confirm Delete - delete button | Click | Delete product | Pass
Confirm Delete - delete button | Click | Success message appears confirming product deleted successfully | Pass









