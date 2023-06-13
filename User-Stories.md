# Users

## Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first & last name/organization name, country, zip code, email, password, and whether I am an adopter or an adoption agency on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the sign-up form:
    - I would like the webiste to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

## Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log-in form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

## Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

## User Profile

- As a logged in adoption agency user: 
  - I would like to be able to update my organization info via the `/user/profile` page - organization name, phone number, country, street address, city, state, and zip code.
    - So that I can keep my organization info up to date so that potential adopters have the latest information about our facility. 
- As a logged in regular user:
  - I would like to be able to update my user info via the `/user/profile` page - first and last name/organization name, phone number, country, street address, city, state, and zip code.
    - So that I can keep my contact information up to date.
  - I would like to be able to update my adopter profile via the `/user/profile/edit` page with a desired pet and its attributes, as well as my own home conditions.
    - So that I can filter searches by my needs and let adoption agencies know what I am looking for and the conditions of my home so that they can find the best match for me.

## Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the landing page.
      - So that I can easily log out to keep my information secure.

# Saved Searches

## Create Search
- As a logged in user, I want to be able to create and save searches with filters for animals that I am interested in.
  - When I'm on the `/search` page:
    - I can click the "Save Search" button to save the search to my saved searches list.
      - So that I can keep track of searches that I've done and wish to continue using in the future.

## View Searches
- As a logged in user, I want to be able to view the searches that I've saved.
  - When I'm on the `/user/search-alerts` page:
    - I can view all the searches I've saved
      - So that I can see previous searches that I've done and go back to them if needed.
    - I can click the "Launch Search" button to go to the `/search/:searchId` page
      - So that I can jump back in to a previous search that I've done and continue looking for an animal to adopt.

## Update Searches
- As a logged in user, I want to be able to update the searches that I've saved.
  - When I'm on the `/user/search-alerts` page:
    - I can click the "Edit" button to update the title of any search that I've saved.
      - So that I can better organize my saved searches.
  - When I'm on the `/search/:searchId` page:
    - I can update the filters that I've put on the search.
      - So that I can update the criteria I am searching by if my needs have changed.

## Delete Searches
- As a logged in user, I want to be able to delete any search that I've saved.
  - When I'm on the `/user/search-alerts` page:
    - I can click the "Edit" button to update the title of any search that I've saved.
      - So that I can delete the searches that I am no longer using.

# Favorites

## Creating Favorites
- As a logged in regular user, I want to be able to add animals to my favorites list.
  - When I'm on the `/search` or `/animals/:id` page:
    - I can click the 💜 button associated with the animal to add it to my favorites list.
      - So that I can save the animals that I am considering putting in an adoption inquiry for. 

## Viewing Favorites
- As a logged in regular user, I want to be able to view the animals that are in my favorites list.
  - When I'm on the `/user/favorites` page:
    - I can see a list of the animals that I have added to my favorites.
      - So that I can see the animals that I am most seriously considering and narrow down my choices before making an inquiry.

## Deleting Favorites
- As a logged in regular user, I want to be able to remove animals from my favorites list.
  - When I'm on the `/search`, `/animals/:id`, or `/user/favorites` page:
    - I can click the 💜 button associated with an animal I have favorited to remove it from my favorites list.
      - So that I can remove animals that I am no longer considering putting in an inquiry for.

# Animals

## Create Animals
- As a logged in adoption agency account, I want to be able to post new animals that are up for adoption.
  - When I'm on the `/new-animal` page:
    - I can write and submit a new animal with pictures and relevant information.
      - So that I can share new animals our facility has with potential adopters. 

## Viewing Animals
- As a logged in _or_ logged out regular user, I want to be able to view a selection of animals that are up for adoption.
  - When I'm on the landing page:
    - I can view 4 animals near me that are suggested based on my location/adopter profile selections.
      - So that I can see suggestions that meet my location/needs.
    - I can search for animals via the search bar based on the zip code that I enter.
      - So that I can find animals that are close to me.
  - When I'm on the `/search` page:
    - I can view up to 40 animals per page that meet the criteria that I have put into my search.
      - So that I can browse the available animals that are up for adoption that meet my needs as an adopter.
    - I can sort the animals by best match (if logged in), nearest, furthest, date added, or random.
      - So that I can further optimize my search.
  - When I'm on the `/animals/:id` page:
    - I can view details about the animal, as well as the associated images and information.
      - So that I can read information about the animal that I am considering adopting.
- As a logged in adoption agency user, I want to be able to view a selection of animals that I have put up for adoption.
  - When I'm on the `/animals` page:
    - I can view up to 40 animals per page that I have listed.
      - So that I can keep track of the animals that we have put up for adoption.
    - I can filter them by the same search criteria as a regular user.
      - So that I can look for an animal that meets an adopter's criteria if we are communicating about it.

## Updating Animals 
- As a logged in adoption agency user, I want to be able to update the information for the animals that I have put up for adoption.
  - When I'm on the `/animals` or `/animals/:id` page:
    - I can click `Edit` to make permanent changes to the animals I have posted.
      - So that I can fix any errors or update information about the animals.

## Deleting Animals
- As a logged in adoption agency user, I want to be able to delete an animal by clicking a Delete button associated with the animal anywhere the animal appears.
  - When I'm on the `/animals` or `/animals/:id` page:
    - I can click `Delete` to permanently delete an animal that I have psoted.
      - So that I can remove animals from the site when they have been adopted 💜




