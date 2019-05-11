There are total 7 RESTFul API is created, I have attached postman json file. Kindly import on your postman to quick check with all the API request and response after project configuration.

# Add Podcast

**URL:** http://[host]/api/v1/podcast/store

**Request:** {"name":"Test","description":"Test","marketing_url":"http://yahoo.com","feed_url":"http://google.com","image":""}

**Response:** {
    "status": "success",
    "podcast": {
        "name": "Test",
        "description": "Test",
        "marketing_url": "http://yahoo.com",
        "feed_url": "http://google.com",
        "updated_at": "2019-05-11 14:11:52",
        "created_at": "2019-05-11 14:11:52",
        "id": 77
    }
}


# Update Podcast

**URL:** http://podcast.test/api/v1/podcast/update/51

**Request:** {"name":"Test 123","description":"Test","marketing_url":"http://yahoo.com","feed_url":"http://google.com","image":""}

**Response:** {
    "status": "success",
    "podcast": {
        "id": 77,
        "name": "Test 123",
        "description": "Test",
        "marketing_url": "http://yahoo.com",
        "feed_url": "http://google.com",
        "image": null,
        "status": "review",
        "created_at": "2019-05-11 14:11:52",
        "updated_at": "2019-05-11 14:15:16",
        "deleted_at": null
    }
}

