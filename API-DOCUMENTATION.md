# API-Routes
This web app uses the following API routes to dynamically update the pages to create a smooth maneuver through the site.

## Videos
* A logged in user may upload/view/edit/delete one of their own videos, without causing a reload instead it rerenders.

    * POST /api/videos
    * GET /api/videos 
    * PUT /api/videos
    * DELETE /api/videos/:id

## Comments
* A logged in user may create, view, update, or delete their comments on videos.

    * POST /api/comments
    * PUT /api/comments
    * DELETE /comments//:id

## User Page
* A logged in user may update their avatar and banner images or their firstname and last names
    * POST /api/users
    * PUT /api/users
  