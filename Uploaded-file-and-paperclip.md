Grape handles uploaded files as Hashie::Mash, but PaperClip says `No handler found for #<Hashie::Mash ...`

Just add and register it:
```ruby
module Paperclip
  class HashieMashUploadedFileAdapter < AbstractAdapter
    # use this accessor if you have paperclip version < 3.3.0
    attr_accessor :original_filename

    def initialize(target)
      @tempfile, @content_type, @size = target.tempfile, target.type, target.tempfile.size
      self.original_filename = target.filename
    end

  end
end

Paperclip.io_adapters.register Paperclip::HashieMashUploadedFileAdapter do |target|
  target.is_a? Hashie::Mash
end
```

That's all!