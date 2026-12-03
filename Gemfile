source "https://rubygems.org"

# Run locally with: bundle exec jekyll serve
# github-pages pins Jekyll and the plugins to what GitHub Pages uses in production.
gem "github-pages", group: :jekyll_plugins
gem "minima", "~> 2.5"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
end

# Windows and JRuby do not include zoneinfo files, so bundle the tzinfo-data gem.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]

# Needed by `jekyll serve` on Ruby 3+.
gem "webrick", "~> 1.8"
