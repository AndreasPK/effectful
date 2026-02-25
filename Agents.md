This project is compiled with a special version of ghc which has:

A new type `Strict# a` which ensures the `a` is evaluted. Strict# is unlifted.

It's used via: fromStrict# and toStrict# to convert from a wrapped evaluated value to lifted and back.