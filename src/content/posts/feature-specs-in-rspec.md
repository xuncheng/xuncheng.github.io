---
title: "Feature specs in RSpec"
pubDatetime: 2013-07-22T00:00:00+08:00
description: "Write end-to-end integration tests in RSpec with Capybara, Fabrication, and reusable support macros."
tags:
  - "Rails"
  - "RSpec"
  - "Tech"
---

So far we've spent *a lot of* time going over controller and model testing, and using **Fabrication** to generate test data. Now it's time to put everything together for integration testing—in other words, making sure those models and controllers all play nicely with other models and controllers in the application. These tests are called *feature specs* in RSpec.

A feature spec covers more ground, and represents how actual users will interact with your code. We write feature specs with *Capybara*, an extremely useful Ruby library to help define steps of a feature spec and simulate real-world use of your application.

## Add additional gems
Add `capybara` and `launchy` in the **Gemfile**

``` ruby
group :test do
  gem "faker", "~> 1.1.2"
  gem "capybara", "~> 2.1.0"
  gem "launchy", "~> 2.2.0"
end
```

and run `$ bundle install`

## A basic feature spec
Capybara lets you simulate how a user would interact with your application through a web browser, using a series of easy-to-understand methods like **click_link**, **fill_in**, and **visit**. These methods let you describe a test scenario for your app.

add a new file **app/spec/features/user\_sign\_in_spec.rb**

``` ruby
require 'spec_helper'

feature "User sign in" do
  scenario "with registered user" do
    user = Fabricate(:user)
    visit signin_path
    fill_in "Email", with: user.email
    fill_in "Password", with: user.password
    click_button "Sign in"
    expect(page).to have_content "Sign in successfully."
    expect(page).to have_content user.full_name
  end
end
```

## A more complicated feature spec
1. refactor `user_sign_in` feature spec using *macros*

define `sign_in` method (in **app/spec/support/macros.rb** file)

Gist: [https://gist.github.com/xuncheng/6051655](https://gist.github.com/xuncheng/6051655)

```ruby file=macros.rb
def sign_in(a_user=nil)
  user = a_user || Fabricate(:user)
  visit signin_path
  fill_in "Email", with: user.email
  fill_in "Password", with: user.password
  click_button "Sign in"
end
```

add a new file **app/spec/features/user\_interact\_with\_queue_spec.rb**

Gist: [https://gist.github.com/xuncheng/6051661](https://gist.github.com/xuncheng/6051661)

```ruby file=user_interact_with_queue_spec.rb
require 'spec_helper'

feature "User interact with the queue" do
  scenario "User adds and reorders videos in the queue" do
    comedies = Fabricate(:category)
    monk = Fabricate(:video, title: "Monk", categories: [comedies])
    south_park = Fabricate(:video, title: "South Park", categories: [comedies])
    futurama = Fabricate(:video, title: "Futurama", categories: [comedies])

    sign_in

    add_video_to_queue(monk)
    expect_video_to_be_in_queue(monk)

    visit video_path(monk)
    expect_link_not_to_be_seen("+ My Queue")

    add_video_to_queue(south_park)
    add_video_to_queue(futurama)

    set_video_position(monk, 3)
    set_video_position(south_park, 1)
    set_video_position(futurama, 2)
    update_queue

    expect_video_position(south_park, 1)
    expect_video_position(futurama, 2)
    expect_video_position(monk, 3)
  end


  def add_video_to_queue(video)
    visit home_path
    find("a[href='/videos/#{video.id}']").click
    click_link "+ My Queue"
  end

  def expect_video_to_be_in_queue(video)
    expect(page).to have_content video.title
  end

  def expect_link_not_to_be_seen(link_text)
    expect(page).not_to have_content link_text
  end

  def set_video_position(video, position)
    within(:xpath, "//tr[contains(., '#{video.title}')]") do
      fill_in "queue_videos[][position]", with: position
    end
  end

  def expect_video_position(video, position)
    expect(find(:xpath, "//tr[contains(., '#{video.title}')]//input[@type='text']").value).to eq(position.to_s)
  end

  def update_queue
    click_button "Update Instant Queue"
  end
end
```

## Footnotes
1. [https://github.com/jnicklas/capybara](https://github.com/jnicklas/capybara)
2. [http://railscasts.com/episodes/257-request-specs-and-capybara](http://railscasts.com/episodes/257-request-specs-and-capybara)
3. [https://www.relishapp.com/rspec/rspec-rails/docs/feature-specs/feature-spec](https://www.relishapp.com/rspec/rspec-rails/docs/feature-specs/feature-spec)
4. [https://www.relishapp.com/rspec/rspec-rails/v/2-13/docs/request-specs/request-spec](https://www.relishapp.com/rspec/rspec-rails/v/2-13/docs/request-specs/request-spec)
5. [http://www.w3schools.com/xpath/xpath_syntax.asp](http://www.w3schools.com/xpath/xpath_syntax.asp)
