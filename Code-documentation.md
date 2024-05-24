# Endpoints
An overview of all endpoints for the backend describing:
* The action performed by calling this endpoint.
* The input it expects from the front-end.
* The response it sends to the front-end.

Every response is in the form of a responseDto containing:
* success: boolean. Represents whether the request was a success.
* data: Object. Contains the information returned by the back-end if the request was successful.
* errors: List<String>. A list containing the errors if the request was a failure.
* validationMessage: String. A string message further explaining what happened in the backend.

For each endpoint the form in which the data is send on a successful request is denoted.

## Book

### book/all
This endpoint expects a Post-request.
Calling this endpoint returns a list of all books in the database including their data.

It expects an input with the following property
* pageNr: Integer

### book/{id}

This endpoint is a request to fetch the appropriate book by its ID.
It expects an input with the following property:
* id

The response is an object containing the requested book and additional information

### book/search
This endpoint expects a Post-request. Calling this endpoint returns a list of all the books based on certain criteria.
It expects an input with either the following properties:
* !!!!


### book/create
This endpoint expects a Post-request.
Calling this endpoint creates a book in the database with the information send along with the request.

It expects an object with the following properties:
* title: String
* description: String
* publishingDate: LocalDate
* imageLink: String
* isbn: String
* authors: List<String>
* categories: List<String>

No data is send back to the front-end only whether the request was successful or not.

### book/update
This endpoint updates an existing book. 

It expects an object with the following properties:
* title: String
* description: String
* imageLink: String
* publishingDate: LocalDate
* isbn: String
* authors: List<String>
* categories: List<String>

If the update was successful there will be a message stating 'Book updated with id.'.

### books/delete/{id}
This endpoint deletes a book by its ID. 

It expects an object with the following property:
* bookId

If the update was successful there will be a message stating 'Book with id deleted'.

## BookCopy

### bookcopy/all
This endpoint is a request to fetch all the appropriate book copies.
Calling this endpoint returns a list of all book copies.

It expects an input with the following property:
* The HttpServletRequest object that contains the request the client made of the servlet.

The response is an object containing a list of book copies and additional information.

### bookcopy/all/{bookId}
This endpoint is a request to return a list of all book copies for a specific book.

It expects an input with the following property:
* The HttpServletRequest object that contains the request the client made of the servlet.

The response is an object containing a list of book copies for the requested book and additional information.


### bookcopy/create
This endpoint expects a Post-request.
Calling this endpoint creates a book copy in the database with the information send along with the request.

It expects an object with the following property:
* state

There is a return response stating that the copy was added. The creation of a book copy can only be done by a Trainer

### bookcopy/update
This endpoint updates an existing book copy. 

It expects an object with the following property:
* state

If the update of the book is successful it will send a return response stating that the copy is successfully updated.

### bookcopy/delete/{bookCopyId}
This endpoint deletes a copy by its book copy ID.

It expects an object with the following property:
* bookCopyId

If the deletion of the copy is successful there is a response object stating that the book copy is deleted with book copy details.


## Category
### CategoryService

This method is used to add a new category to the database. It checks if the category already exists, and if it doesn't it adds it sets the name and saves it to the database.

## Filter
The filter method is a used to Filter every HTTP request that is given and perform a token validation. It fetches the 'Authorization' header from the request, which should contain the token. 
If the token is present, it will fetch the corresponding user from the database, and proceed with the next filter in the chain.
If it doesn't, it will send an error and stops any further processing.

## Loan

### loan/all
This endpoint request a return containing a list of all the existing loans.

### loan/{id}
This endpoint executes a request to return a specific loan given by an ID.

It expects an object with the following property:
* id

The response is an object containing the loan including additional information.

### loan/user/all
This endpoint executes a request to return all the loans of a specific user.

It expects an object with the following property:
* user

The response is an object containing a list of all the loans of the user.

### loan/user/{id}
This endpoint executes a request containing all the loans for a specific user by user ID.

It expects an object with the following property:
* userId

The response is an object containing the loan for the requested user and additional information 

### loan/search
This endpoint expects a Post-request.
Calling this endpoint returns a list of all loans in the database based on the criteria.

### loan/create
This endpoint expects a Post-request.
Calling this endpoint creates a new loan.

It expects an object with the following properties:
* startingDate
* endDate
* state
* user
* bookCopy

If the creation is successful, there will be a response stating 'Loan created successfully'.

### loan/update
This endpoint updates an existing loan. 

It expects an object with the following properties:
* startingDate
* endDate
* state
* isActive

If the update is successful, there will be a response stating 'Loan updated successfully'.

### loan/delete/{id}
This endpoint deletes a loan by its ID.

It expects an input with the following property:
* loanId

If the deletion is successful, there will be a response stating 'Loan deleted successfully'.

## Reservation

### reservation/all
This endpoint expects a Get request. Calling this endpoint returns all the existing reservations in the database.

### reservation/{id}
This endpoint expects a Get request. Calling this endpoint returns all the reservations with a given ID. 

It expects an input with the following property:
* reservationId

### reservation/user/all
This endpoint expects a Get request.
Calling this endpoint returns all the reservations for the user that is currently logged in.

### reservation/user/{id}
This endpoint expects a Get request. Calling this endpoint returns all the reservations of a specific user by user ID.

It expects an input with the following property:
* id

### reservation/search
This endpoint expects a Post-request.
Calling this endpoint returns a list of reservations based on a certain criteria.

### reservation/create
This endpoint expects a Post-request.
Calling this endpoint creates a new reservation.

It expects an input with the following properties:
* requestDate
* reservationStatus

If the request is successful, there will be a response stating 'Reservation created successfully'.

### reservation/update
This endpoint updates an existing reservation. 

It expects an input with the following properties:
* reservationRequest
* date
* user

If the request is successful, there will be a response stating 'Reservation updated successfully'.

### reservation/delete/{id}
This endpoint deletes a reservation by its given ID.

It expects an input with the following property:
* reservationId

If the request is successful, there will be a message stating 'Reservation deleted successfully'.


## User

### user/all
This endpoint expects a Post request.
Calling this endpoint returns a list containing all the users in the database.

### user/{id}
This endpoint expects a Get request.
Calling this endpoint returns a user with the given id.

It expects an input with the following property: 
* id

The data send back to the front-end is an object containing the following properties:
* id: Long.
* firstName String.
* lastName String.
* email String.
* role
* reviews List<Long>. The ids of all reviews connected to this user.
* reservations List<Long>. The ids of all reservations connected to this user.
* loans List<Long>. The ids of all loans connected to this user.

### user/search
This endpoint expects a Post request.
Calling this endpoint creates a search for users based on certain criteria.

### user/create
This endpoint expects a Post request.
Calling this endpoint creates a new user.

It expects an object with the following properties:
* firstName
* lastName
* email
* hashedPassword
* role

### user/update
This endpoint updates an existing user.

It expects an object with the following properties:
* firstName
* lastName
* email
* hashedPassword
* role

If the update is successful, there will be a response stating 'User updated successfully'.

### user/delete/{id}
This endpoint deletes an existing user given the ID.

It expects an object with the following property
* id

If the deletion is successful, there will be response stating 'User deleted successfully'.

### user/login
This endpoint expects a Post request.
Calling this end point logs in a user.

It expects an object with the following properties:
* email
* password

It will send a response to the back-end containing:
* firstName
* userToken
* role

### user/logout
This endpoint expects a Post request.
Calling this endpoint logs out a user.

If the log out is successful, there will be a response stating 'User is logged out'.



