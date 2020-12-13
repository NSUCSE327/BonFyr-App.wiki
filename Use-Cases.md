# Use Cases
## Use Case: View Demographic Information about Specific Campground.

**Actors**: Camper

**Scope**: Software system

**Purpose**: A camper needs to visit a camp’s page and view its price, location, description and weather information, so that he/she can decide if the camp would be an ideal choice.

**Type**: Primary

**Overview**: After navigating to a Campground page, camper is able to see demographic information about the campground.

### Typical course of events:


| Actor Action | System Response |
|:--------------|:----------------|
| 1. From Homepage, click on "View our Campgrounds" button.| 2. System redirects to the "Campgrounds page". ||
| 3. Camper clicks on "More Info" button in the desired Campground thumbnail.| 4. System redirects to the Campground's page. 
| 5. Camper can see demographic information such as address, price, description and author's name. |



### Alternative Courses:

3a. Camper searches for a camp and then clicks on "More Info" in of the resulted campgrounds to see if it redirects
to the page of the camp.

3b. As a logged in user, if camper has added campgrounds of his/her own, camper navigates to his/her profile and clicks
on any of the campgrounds listed under "My Campgrounds" to see if it leads to the camp’s page.

### Exceptions:

* Network error fails to load campground page.
* Campground deleted before its page loads.

### Pre-condition:

Camper is in the Homepage.

### Post-conditions:

* **Successful**: Demographic Information can be seen in the specific Campground page.
* **Unsuccessful**: Redirect to campgrounds page with flash error message.

-------------------------------------

## Use Case: Send Mail to Camper.

**Actors**: Camper

**Scope**: Software system

**Purpose**: A camper needs to send email to another camper so that he/she can arrange a booking or gain more information about desired camp.

**Type**: Primary

**Overview**: After navigating to another camper's page, a camper can choose to send email to the particular camper.

### Typical course of events:


| Actor Action | System Response |
|:--------------|:----------------|
| 1. Camper navigates to a Campground page.
| 2. Camper clicks on the author’s profile link next to "Submitted by". | 3. System redirects to author’s profile page. ||
| 3. Camper clicks on "Mail Camper" link/button.| 4. System redirects to "Send Mail" page with a form for submitting mail. 
| 5. Camper fills up the text field and clicks on "Send".|



### Alternative Courses:


### Exceptions:

* Network error..
* Sender Camper not logged in.

### Pre-condition:

Camper is logged in.

### Post-conditions:

* **Successful**: System redirects to author’s profile with flash message "Mail sent successfully."
* **Unsuccessful**: System redirects to login page/author’s profile with flash message "You need to be logged in to send mail to a camper"/"Unidentified error. Please try again."

-------------------------------------

