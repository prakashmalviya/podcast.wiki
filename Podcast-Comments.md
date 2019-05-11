# Add Comment

**URL** http://[host]/api/v1/comments/store

**Request:** {"podcast_id":"50","author_name":"Test1","author_email":"test@test.com","author_comment":"this is the test comment"}

**Response:** {
    "status": "success",
    "podcast": {
        "podcast_id": "50",
        "author_name": "Prakash",
        "author_email": "test@test.com",
        "author_comment": "this is the test comment",
        "updated_at": "2019-05-11 14:23:30",
        "created_at": "2019-05-11 14:23:30",
        "id": 4
    }
}

# Flag Comment

**URL** http://[host]/api/v1/flag-comment/2

**Response:** {
    "status": "success",
    "message": "Comment deleted successfully"
}