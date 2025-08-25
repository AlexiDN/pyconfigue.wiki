# DynamicFileProvider

## I- When to use it

This provider is used to define configuration variables through files. In opposition to [StaticFileProvider](StaticFileProvider), it is dynamic meaning it will load all the files listed, create the configuration object at eack access to a configuration key. To keep it efficient, in reality it will load the configuration one time then will use it until the any of the configuration files changes.

## II- How to use it

Use this like the [StaticFileProvider](StaticFileProvider).

## III- Options

It shares the same options than the [StaticFileProvider](StaticFileProvider).