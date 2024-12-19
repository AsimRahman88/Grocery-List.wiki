# Grocery List Website
![image](https://github.com/user-attachments/assets/d130f436-8674-407d-9923-9ece16333ff8)

## useState hook
items:
* Purpose: Stores the list of items fetched from the API.
* Initial Value: An empty array ([]).
* Usage: Updated when items are fetched from the API or when new items are added/removed.

![image](https://github.com/user-attachments/assets/73c1dade-74b2-407a-bc5c-824531419758)

## Fetch API Data
* fetches data from http://localhost:3500/items, which is expected to return a list of items in JSON format.
* asynchronous function, fetchItems, is defined within useEffect to handle the API call
* Sends a GET request to the API.
* Throws an error if the response is not successful (i.e., status code is not 200-299).
* Converts the API response to JSON and updates the items state with the fetched data using setItems.
![image](https://github.com/user-attachments/assets/8f5d057e-e25d-4b97-861e-25e909209ba3)


## CRUD Operations
1. Create (Add an Item)
* Function: addItem
* Description: Adds a new item to the list and sends a POST request to the backend API to save it.
* Steps:
> 1. Creates a new item object with a unique ID, a checked status (default: false), and the item name.
> 2. Updates the state using setItems to include the new item.
> 3. Sends a POST request to the API with the new item's data in JSON format using the apiRequest utility.
> 4. If the API call fails, the error message is stored in fetchError.

![image](https://github.com/user-attachments/assets/cb846f93-052a-4efe-b1c2-a89c1d12aa4e)

2. Read (Fetch Items)
* Implemented in: useEffect
* Description: Fetches the list of items from the backend API when the app loads.
* Steps:
> 1. Sends a GET request to the API using the fetch function.
> 2. If the request is successful, updates the items state with the fetched data.
> 3. If an error occurs, stores the error message in fetchError.
> 4. Manages a loading state using isLoading to indicate the data-fetching process.



3. Update (Mark an Item as Checked/Unchecked)
* Function: handleCheck
* Description: Toggles the checked status of an item and updates it on the backend.
* Steps:
> 1. Uses map to create a new list where the checked status of the target item (matched by its ID) is toggled.
> 2. Updates the state with the modified list.
> 3. Sends a PATCH request to the API with the updated checked status for the item.
> 4. If the API call fails, the error message is stored in fetchError.

![image](https://github.com/user-attachments/assets/e9893b06-f9a8-44b6-a58f-b9608d31f953)

4. Delete (Remove an Item)
* Function: handleDelete
* Description: Removes an item from the list and deletes it from the backend.
* Steps:
> 1. Filters the current list to exclude the item with the specified ID.
> 2. Updates the state with the filtered list.
> 3. Sends a DELETE request to the API to remove the item from the backend.
> 4. If the API call fails, the error message is stored in fetchError.

![image](https://github.com/user-attachments/assets/e392addb-8b5f-41af-b0e6-a1196547810c)

Utility Function: apiRequest
* Centralizes API requests and error handling.
* Parameters:
> * url: The API endpoint.
> * optionsObj: Configuration for the fetch request (e.g., method, headers, body).
> * errMsg: Custom error message (default: null).
* Workflow:
> 1. Sends the request to the API using the fetch method.
> 2. If the response is unsuccessful, throws an error with a custom message.
> 3. Captures and returns any error message.

![image](https://github.com/user-attachments/assets/7da2c21d-9d76-4748-90fc-259024f500b4)
