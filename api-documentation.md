# API-Routes

## Users

* `GET /api/session` - Restore user
* `POST /api/users` - Sign up
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

## Sketch Books

* `Get /api/sketchBooks` - Get all sketchbooks
* `Get /api/sketchBooks/:id` - Get all the sketches from a particular sketchbook
* `GET /api/sketchBooks?tagName` - Get all sketchbooks associated with a tag (Queries: name)

## Sketches

* `GET /api/sketches/:id` - Get a particular sketch
* `POST /api/sketches` - Create a new sketch
