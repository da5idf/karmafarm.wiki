## Users

* C: As a new user, I'd like to be able to sign up for an account.
> * There are four types of users:
> 1. Farm owner-- this is the owner of the farm who can grant permission to farm staff 
> 2. Farm staff-- staff of the farm
> 3. Restaurant owner-- the person who creates the restaurant account. This person can grant permissions to restaurant staff
> 4. Restaurant staff-- a member of a restaurant team.
* R: As a current user, I want to be able to see my teammates and profile page.
* U: As a current user, I'd like to be able to update my profile (contact numbers, address etc).

## Orders

* C: As a restaurant user, I can create an order for my restaurant. The order will be the restaurant's shopping cart until submitted.
* R: As a restaurant user, I can view my orders, current and past. 
* U: As a restaurant user, I can update my current order. 
* D: As a restaurant user with 'owner' status, I can delete a future order. 

### Order Page
* An order page will list out each item in the order with price and quantity details.
* There will be a button to prompt users to add items to their order. This will link to a product list.

## Feedback
* C: As a restaurant user I can submit feedback about orders or more specifically, about items on an order.
* R: As a restaurant user I can read all feedback I have given.
* U: As a restaurant user I can update my feedback.
* D: As a restaurant user I can delete my feedabck.

## Products

A product is simply a good sold by the farm. 

* C: As a farm user, I can create a product.
* R: As any user I can view a list of products with attributes like price.
* U: As a farm user I can update a product. 
* D: As a farm user I can delete a product. 

## Invoices

* Each order will have a button to generate an invoice using easy-invoices npm package.

# Bonus Features

## Follow Products

* As a user I can follow a product to know when it will become active

## Messaging Component

* As a user I can message the farm owner to correspond about my order