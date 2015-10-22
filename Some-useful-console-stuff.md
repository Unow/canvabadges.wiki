## How to launch the ruby console while loading canvabadges environment?

I've created a little script and put it in my project root folder:

```bash
# ruby_console.sh
#!/bin/sh
export RACK_ENV=production
bundle exec irb -r ./canvabadges.rb
```

It only set production environment and launch irb console loading canvabadges.rb file. When connected to your production app, just launch the script: ./ruby_console.sh

Of course you have to set chmod properly (700 at least). 

## How to check your badge config domains

Sometimes users don't set badge urls as they should. Open backpack expect you to set absolute url and not relative ones. You can check your domains like this:

```ruby
BadgeConfig.all.select{|b| !b.settings["badge_url"].nil?}.map{|b| b.settings["badge_url"].split("/")[2]}.uniq
```

We simply split by "\". So if you have a badge url like this: "https://badge.domain.com/mybadge/image.png"
It will take the third element "badge.domain.com". But if you have relative path, you won't get a domain at all, so you'll know that some badges aren't set properly. 


## How to set domain properly?

Here is a little script I wrote:

```ruby
url = []

badge_domain = "your_badge.domain.com"

BadgeConfig.all.each do |bc|
  settings = bc.settings
  badge_url = settings["badge_url"]
  if badge_url && !badge_url.include?(badge_domain) && !badge_url.include?("data:") && !badge_url.include?("http")
    settings["badge_url"] = "https://#{badge_domain}#{settings["badge_url"]}"
    url << settings
    #bc.settings = settings
    #bc.save
  end
end

puts url.map{|i| i["badge_url"]}.uniq
```

The first time, run this script with those two lines commented and look at the output of the last command. It will print out all modified badge_url so you can check if everything seems to be fined. The script normally exclude all badges set using the badge editor functionnality and all badge with an absolute url (thanks to "http"). 

If everything is fine, rerun the script in your console without any comments. 

## How to migrate badge domain?

Well... At least for badge configuration (because badges url are also stored in awarded badges...), the script is quite the same as the previous one:

```ruby

url = []

old_badge_domain = "old.badges.com"
new_badge_domain = "new.badges.com"

BadgeConfig.all.each do |bc|
 settings = bc.settings
 badge_url = settings["badge_url"]
 if badge_url && badge_url.include?(old_badge_domain)   
  settings["badge_url"] = settings["badge_url"].gsub(old_badge_domain, new_badge_domain)
  url << settings
  #bc.settings = settings
  #bc.save
 end
end
puts url.map{|i| i["badge_url"]}.uniq
```

Again, launch it with comments to check everything is fine, then remove comments.

## How to set https instead of http?

Again, same script:

```ruby
url = []
BadgeConfig.all.each do |bc|
  settings = bc.settings
  badge_url = settings["badge_url"]
  if badge_url && badge_url.include?("http://")
    settings["badge_url"] = settings["badge_url"].gsub("http:", "https:")
    url << settings
    #bc.settings = settings
    #bc.save
 end
end

puts url.map{|i| i["badge_url"]}.uniq
```

And that should do it. 