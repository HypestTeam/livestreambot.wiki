If you want to set this up on your own subreddit you've come to the right place.

### Moderator Permissions Required

The bot requires the config and wiki permissions. Nothing else is needed.

- **config**: This is needed for editing the sidebar.
- **wiki**: This is needed for editing the wiki.

### Sidebar

When the bot modifies the sidebar, it modifies the sidebar based on the start and end block.

For example given this sidebar:

```
Rules of Subreddit:

1. Do not be mean
2. Do not post off topic things

The bot will not touch this.

###### START STREAM LIST
The bot modifies stuff starting from here
###### END STREAM LIST

The bot will not touch this.
```

Currently there is no way to edit the h6 stream start and end but if needed the feature will be added.

After setting up the start and end of the stream list, the bot will update that portion using the config value `top_cut` and `format`.

For example, given a `top_cut` of 5 then 5 streams will be shown in the sidebar. All stream entries in the sidebar will be an unordered list item, i.e. `- format[game]`.

#### Format Mini-Language

As mentioned above, every stream entry in the sidebar is prefixed with `- ` and then formatted based on the type of game is being streamed.

The format can use specific variables that replace certain information.

Variable | Description 
:--------|:-----------
name     | The username of the streamer
viewers  | The number of viewers in the stream.
url      | The stream URL of the streamer.

So, for example if we wanted to list the streams from *Super Smash Bros.* then we'd have the following configuration:

```json
"games": [ "Super Smash Bros." ],
"format": {
    "Super Smash Bros.": "[{name}]({url}) -- {viewers} viewers"
}
```

And then the sidebar would be updated as:

```
###### START STREAM LIST
- [coolguy](https://twitch.tv/coolguy) -- 1212 viewers
- [otherguy](https://twitch.tv/otherguy) -- 932 viewers
###### END STREAM LIST
```

#### Sample CSS

Since this requires some CSS to hide the stream list's h6 element you can just put in:

```css
.titlebox h6 {
  display: none;
}
```

and it will hide the h6 element showing the stream list.

### Wiki

The wiki doesn't need anything special to be configured unlike the sidebar. There's currently no way to disable it.