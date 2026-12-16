source 'https://rubygems.org'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end

ruby '3.3.14'
gem 'rails', '~> 8.1.0'

# Rails defaults
gem 'puma', '~> 8.0'
gem 'sass-rails', '~> 6.0'
gem 'uglifier', '>= 4.0'
gem 'coffee-rails', '~> 5.0'
gem 'turbolinks', '~> 5'
gem 'jbuilder', '~> 2.5'
group :development, :test do
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'capybara', '~> 3.40'
  gem 'selenium-webdriver'
end
group :development do
  gem 'web-console', '>= 4.0'
  gem 'listen', '>= 3.0.5'
  gem 'spring', '~> 4.0'
  gem 'spring-watcher-listen', '~> 2.1'
end

# learn-rails
gem 'bootstrap-sass'
gem 'gibbon', '~> 4.0'
gem 'high_voltage', '~> 5.0'
gem 'jquery-rails'
group :development do
  gem 'better_errors'
  gem 'rails_layout'
end
group :development, :test do
  gem 'sqlite3', '~> 2.0'
end
group :production do
  gem 'pg', '~> 1.0'
end
group :test do
  gem 'minitest', '< 6'
  gem 'minitest-spec-rails', '~> 7.0'
end
