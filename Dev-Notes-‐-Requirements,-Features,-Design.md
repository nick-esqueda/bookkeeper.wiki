# Main Purpose 

keep an inventory of books lacey has, and record what she's read/not read.

## Requirements & Features

CRUD books

CRUD book categories

  - only 1 category per book

CRUD book notes/comments

tag a book to a category

see how many books you have in each category

also see how many books are READ in each category

"read" status - complete/Did Not Finish/unread

sort and filter through books (in categories and all)

books can have "editions"

  - should be able to filter on the book edition (similar to "author" or another field)

can have notes/comments on books

wishlist page

  - add books to a wishlist

  - add comment/note on the wishlist book

  - add a link back to where she first saw/heard about the book

sort/filter books

  - ex: filter for all books with X category, and sort by author.

search through books

  - ex: search for authors that start with "bo" in X category.

book tags
  - "tag" books with certain tags, ex: "summer", "scary", "wholesome"


## API Endpoints:

### Book Categories

`GET /book-categories`

`POST /book-categories`

`GET /book-categories/{categoryId}`

`PUT /book-categories/{categoryId}`

`DELETE /book-categories/{categoryId}`

### Books

`GET /books?query={},readStatus={},categoryId={},bookTagIds={},sortBy={},sortDir={},pageNum={},pageSize={}`

`POST /books`

`GET /books/{bookId}`

`PUT /books/{bookId}`

`DELETE /books/{bookId}`

### Book Tags

`GET /book-tags?sortBy={},sortDir={},pageNum={},pageSize={}`

  - fast-follow: search

    - this enables searching for a tag when user wants to filter books by tags.

`POST /book-tags`

`GET /book-tags/{tagId}`

`PUT /book-tags/{tagId}`

`DELETE /book-tags/{tagId}`

