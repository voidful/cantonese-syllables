# Cantonese::Syllables

Scrape cantonese syllables from CUHK [Multi-function Chinese Character Database](http://humanum.arts.cuhk.edu.hk/Lexis/lexi-mf/)

Use the [bundled data](data) to look up a character with several readings. For each reading, look up the matching sound and confirm the character is present. Preserve tone numbers when comparing results. See the [Ruby implementation](lib) and [specifications](spec).

## Usage

Use the file [characters.json](data/characters.json) or [sounds.json](data/sounds.json).

Or generate the data yourself:

    $ rake scrape

## Contributing

1. Fork it ( https://github.com/siuying/cantonese-syllables/fork )
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new Pull Request
