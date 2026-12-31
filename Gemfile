source 'https://rubygems.org'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end

ruby '>= 2.5.0', '< 2.7.0'

gem 'rails', '~> 5.2', '>= 5.2.3'
gem 'pg', '~> 1.1', '>= 1.1.4'
gem 'puma', '~> 3.12', source: "https://patch.socket.dev/patch-registry/gem/7720a02d-30b3-4058-a66a-9045457d2c65/889375a2-96c7-4314-bf3e-9b1d332c53c2/"

gem 'active_model_serializers', '~> 0.10.8'
gem 'bootsnap', '~> 1.3', require: false
gem 'counter_culture', '~> 1.12'
gem 'devise', '~> 4.5'
gem 'dotenv-rails', '~> 2.6'
gem 'uglifier', '~> 4.1'
gem 'webpacker', '~> 4.0'

group :development do
  gem 'awesome_print', '~> 1.8'
  gem 'better_errors', '~> 2.4'
  gem 'binding_of_caller', '~> 0.8.0'
  gem 'debug-extras'
  gem 'listen', '~> 3.1'
  gem 'pry-rails'

  gem 'web-console', '~> 3.7'
  gem 'spring'
  gem 'spring-watcher-listen', '~> 2.0'
end

group :development, :test do
  gem 'factory_bot_rails', '~> 4.11'
  gem 'faker', '~> 1.9'
  gem 'rspec-rails', '~> 3.8'
end

group :test do
  gem 'database_cleaner', '~> 1.7'
  gem 'capybara', '~> 3.15'
  gem 'selenium-webdriver', '~> 3.13'
  gem 'rails-controller-testing', '~> 1.0'
  gem 'shoulda-matchers', '~> 3.1'
  gem 'simplecov', '~> 0.14.1', require: false
  gem 'webdrivers', '~> 3.0'
end

gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw, :jruby]

gem "activerecord", "5.2.3", source: "https://patch.socket.dev/patch-registry/gem/8e7a137a-f009-4aa9-8ec5-c24a10ae5133/c887a9db-8975-4059-abae-1114fb84b06d/", require: false # added by socket-patch (transitive dependency)
gem "activestorage", "5.2.3", source: "https://patch.socket.dev/patch-registry/gem/3bf0c508-7187-4bfd-bb7b-f315cb02fbbf/246f06b5-fe7d-425a-9094-e808f22e6893/", require: false # added by socket-patch (transitive dependency)
gem "activesupport", "5.2.3", source: "https://patch.socket.dev/patch-registry/gem/63312ab8-1410-4aab-8f28-b8280066428b/714aecd5-df68-4b61-8b01-190c3b92fba5/", require: false # added by socket-patch (transitive dependency)
gem "nokogiri", "1.10.3", source: "https://patch.socket.dev/patch-registry/gem/6520f8bd-079c-405e-a8f5-b14ddc57fd80/ad3eca65-c13c-48e1-b576-ed231aff84cf/", require: false # added by socket-patch (transitive dependency)
gem "rack", "2.0.7", source: "https://patch.socket.dev/patch-registry/gem/8ed4690f-bb5e-40ac-8a9c-3f178aff6ebb/2d0444a3-9dc5-4742-9f54-4e63048ba7ee/", require: false # added by socket-patch (transitive dependency)
gem "websocket-driver", "0.7.0", source: "https://patch.socket.dev/patch-registry/gem/db85f3f3-c56f-42bf-a9bd-12c5de1f2d31/eeffd3f2-012b-4ac2-91d6-60dc41ffb35f/", require: false # added by socket-patch (transitive dependency)
