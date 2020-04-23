### Hello everyone, welcome to `unix.bio` blog.

Here is the detailed config document, **you don't need to understand everything**. Don't worry, No matter how many config items you fill in, the blog will always run normally! 

<br/>

### Blog Config

The configuration of the Blog uses the `blog.config.js` file in the root directory.

```js
{
  // your name, default is 'Anonymous'
  author: 'Witt',

  // blog title, show on the browser's tab
  title: 'Witt - unix.bio',

  // blog description, provide for search engine display
  description: '',

  // your short introduction, show at the top of each page
  summary: '',

  language: 'en-us',

  // number of the homepage list
  latestLimit: 5,

  // common label texts
  labels: {
    default: 'posts',
    latest: 'latest',
    list: 'all posts',
  },

  // your social names
  email: 'unix.bio@gmail.com',
  github: 'unix',
  twitter: 'echo_witt',
  domain: 'unix.bio',
  
  // page view analysis, you can register here: http://analytics.google.com
  googleAnalytics: 'UA-110371817-3',

  // show article views, 
  // submit your domain name here to use: https://github.com/unix/views-show/blob/master/src/domains.yml
  enableViews: false,
  
  // layout styles 
  layouts: {
    pageWidth: '750px',
    pageWidthMobile: '88vw',
    pageFontSize: '1rem',
  },
```

**Note: Do you want any new configs? [please let me know](https://github.com/unix/unix.bio/issues/new).**

<br/>

### Article Config

You should notice, there are `meta` configuration items in each `.mdx` file:

```js
export const meta = {
  // REQUIRED! article title.
  title: 'Hello World',

  // REQUIRED! create date. 
  // the file created using the `npm run post` command will automatically fill in this. 
  date: '2019-06-03T11:38:04.563Z',

  // Optional. description for search engine and social media.
  description: '',

  // Optional. image for search engine and social media.
  // If others share your articles on social media, this image will be displayed first.
  // must be a complete url address.
  image: 'https://i.imgur.com/xxxxx.png',
}
```












