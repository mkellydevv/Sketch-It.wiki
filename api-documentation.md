# API-Routes

## Users

* `GET /api/session` - Restore user
* `POST /api/users` - Sign up
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

## Sketch Books

* `GET /api/sketchBooks` - Get all sketchbooks
* `GET /api/sketchBooks?tagName` - Get all sketchbooks associated with a tag (Queries: name)
* `GET /api/sketchBooks/:id` - Get all the sketches from a sketchbook
* `GET /api/sketchBooks/:id?first` - Get the first sketch from a sketchbook
* `POST /api/sketchBooks` - Create a new sketchbook

## Sketches

* `GET /api/sketches/:id` - Get a sketch
* `POST /api/sketches` - Create a new sketch
* `PUT /api/sketches/:id` - Update a sketch

## joinSketchBooksTags

* `POST /api/joinSketchBookTags` - Update the count of a tag for a sketchbook
