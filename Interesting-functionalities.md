# Interesting functionality 1
## Top 3 most popular travels
This functionality displays the three most popular travels. It provides users with insight into trending or highly recommended travel options based on the metric of most bought travels.

The implementation is in this lines:

- `Travel.php` model from line **_185 to 194:_**
  - `getTopThreePopular()` <br>
  
- File `TravelController.php` from **_line 15 to 23:_** 
  - `index()` <br>

- View `travel.index` in **_line 10:_**
  - We use a foreach cycle that shows the top three travels purchased in the `Temporal Adventures` online store.

# Interesting functionality 2
## Top 3 rated community posts
This functionality showcases the three highest-rated community posts. It allows users to discover valuable content or discussions that have received positive feedback from other members, indicating their quality or relevance.

The implementation is in this lines:

- File `CommunityPostController.php` in **_line 21 and line 27:_**
  - `$arrayTopThreePosts = CommunityPost::getTopThreeRated()` <br>

- File `CommunityPost` model from **_line 152 180:_**
  - `getTopThreeRated()` <br>

- View `communitypost.index` in **_line 21:_**
  - `@foreach ($viewData["topThree"] as $post)`

# Interesting functionality 3
## Choose a random travel
This functionality adds an element of surprise and adventure to the travel planning experience by allowing users to randomly select a travel destination from a curated list. Users can simply click a button to generate a random travel suggestion, offering an opportunity to explore new places and experiences they may not have considered otherwise.

The implementation is in this lines:

- File `TravelController.php` from **_line 37 to 42:_**
  - `random()` <br>

- View `travel.index` in **_line 31:_**
  - `<button onclick="location.href='{{ route('travel.random') }}'"
            class="btn btn-primary">@lang('app.content_travels.random')</button>`

# Interesting functionality 4
## Generate PDF for Orders
This functionality enables users to generate PDF documents summarizing their orders. Whether it's for personal records, sharing with colleagues, or printing for offline reference, this feature streamlines the process of converting digital order information into a printable format.

The implementation is in this lines:

- File `OrderController.php` from **_line 19 to 48:_** there we have two functions. 
  - `downloadPDF` <br>
  - `generatePDF` 

- File `orders.blade.php` in **_line 36:_** <br>
  - We are using a button to reference the `order.download` function.