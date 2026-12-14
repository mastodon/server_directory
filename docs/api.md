## default-servers API

the default-servers endpoint is exposed by the joinmastodon-api app

GET `/v2/default-servers`

returns a list of default-server objects
```
[
  {
    domain: String
    weight: Integer
    languages: Array[String]
    countries: Array[String]
  }
]
```

example object:
```
{
  domain: test.server
  weight: 100
  languages: ["en"]
  countries: ["de", "gb"]
}
```

### Development on this endpoint
the joinmastodon-api app provides a test endpoint

generate sample data in the joinmastodon-api app:
`RAILS_ENV=development bundle exec rake dev:populate_sample_data`

run server:
`RAILS_ENV=development ADMIN_NAME=admin ADMIN_PASSWORD=password rails s`

test endpoint:
GET `localhost:3000/v2/default-servers-test`
