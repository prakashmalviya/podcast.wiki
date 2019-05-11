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

**URL:** http://[host]/api/v1/podcast/update/51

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

# Approve Podcast

**URL:** http://[host]/api/v1/podcast/approve

**Request:** {"id":"77"}

**Response:** {
    "status": "success",
    "podcast": {
        "id": 77,
        "name": "Test 123",
        "description": "Test",
        "marketing_url": "http://yahoo.com",
        "feed_url": "http://google.com",
        "image": null,
        "status": "published",
        "created_at": "2019-05-11 14:11:52",
        "updated_at": "2019-05-11 14:17:42",
        "deleted_at": null
    }
}

# Get All Published Podcast

**URL:** http://[host]/api/v1/published

**Response:** {
    "status": "success",
    "podcasts": {
        "current_page": 1,
        "data": [
            {
                "id": 50,
                "name": "TEST21",
                "description": "Test 123123",
                "marketing_url": "http://yahoo.com",
                "feed_url": "http://google.com",
                "image": null,
                "status": "published",
                "created_at": "2019-05-11 06:25:13",
                "updated_at": "2019-05-11 07:18:19"
            },
            {
                "id": 53,
                "name": "PRECIOUS nose'; as.",
                "description": "Occaecati eligendi impedit ut dolores aut. Molestiae et est ut illo. Consequuntur velit eos autem esse. Aut numquam voluptate exercitationem perferendis.",
                "marketing_url": "http://gerhold.biz/cum-omnis-voluptates-voluptas-quibusdam.html",
                "feed_url": "http://boehm.com/voluptatem-voluptas-velit-nam-est",
                "image": null,
                "status": "published",
                "created_at": "2019-05-11 06:25:13",
                "updated_at": "2019-05-11 06:25:13"
            },            
        ],
        "first_page_url": "http://podcast.test/api/v1/podcast/published?page=1",
        "from": 1,
        "last_page": 2,
        "last_page_url": "http://podcast.test/api/v1/podcast/published?page=2",
        "next_page_url": "http://podcast.test/api/v1/podcast/published?page=2",
        "path": "http://podcast.test/api/v1/podcast/published",
        "per_page": 12,
        "prev_page_url": null,
        "to": 12,
        "total": 23
    }
}

# Get Podcast By ID

**URL:** http://[host]/api/v1/podcast/50?comments=0

**Response:** {
    "status": "success",
    "podcast": {
        "id": 77,
        "name": "Test 123",
        "description": "Test",
        "marketing_url": "http://yahoo.com",
        "feed_url": "http://google.com",
        "image": null,
        "status": "published",
        "created_at": "2019-05-11 14:11:52",
        "updated_at": "2019-05-11 14:17:42", 
    }
}

# Delete Podcast By ID

**URL:** http://[host]/api/v1/podcast/50

**Response:** {
    "status": "success",
    "message": "Podcast deleted successfully"
}


