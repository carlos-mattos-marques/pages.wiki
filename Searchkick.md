#### Searchkick

Searchkick is not just an basic wrapping of the `Elasticsearch DSL`, actually it is an smart and quite clever search engine, it also learns based on previous searchs.

- So **sucess** would match **success**, a common misspelling.

- Stemming plurals like **parties** matching **party**.

- Handle special characters by itself.

- Auto-Reindex asynchronously with no excessive requests to the cluster and no downtime.

- Search `autocomplete` made easy.
  - ![ac](https://user-images.githubusercontent.com/58700411/80827613-8cc32a80-8bba-11ea-9722-0d180dbd430d.png)

- Custom results scoped by user.
- Suggestions
  - <img width="401" alt="S" src="https://user-images.githubusercontent.com/58700411/80827822-b67c5180-8bba-11ea-8c7e-40f16b6c11d6.png">

All of the above could have been done with *elasticsearch-rails* or *elasticsearch-ruby*, but the overhead on engineering and code writing for the developer would be massive.

Some real word battle tested samples of searchkick:

##### Model:

```ruby
class Community < ApplicationRecord

  searchkick  locations: [:location],
          inheritance: true,
          match: :word_start,
          word_start:  %w(name description care_type),
          default_fields: %w(name description care_type),
  				suggest: %w(care_type name),
          callbacks: :async

  after_commit :reindex_associations
 
  def reindex_associations
    listings.reindex
  end
  
  def search_data
    {
      id: id,
      slug: slug,
      location: { lat: lat, lon: lon },
      listings: listings,
      community_kw_values: community_kw_values,
      units_available: units.available,
      monthly_rent_lower_bound: monthly_rent_lower_bound,
      monthly_rent_upper_bound: monthly_rent_upper_bound
    }
  end
```

##### Controller:

```ruby
@communities = Community.search(community_params[:q] || '*', search_options)

CommunitySerializer.render(@communities)
```

