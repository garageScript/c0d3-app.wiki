# Promise.all vs Includes
When implementing [`session query`](https://github.com/garageScript/c0d3-app/pull/159/files), we had to decide between:
* (40ms) [using `Promise.all(....)` for 3 queries](https://user-images.githubusercontent.com/686933/80263911-0dc47400-8647-11ea-83aa-1122435620b8.png)
* (60ms) [using 3 sequential queries](https://user-images.githubusercontent.com/686933/80263912-0ef5a100-8647-11ea-98b3-7a6b531d3957.png)
* (138ms) [using 1 query](https://user-images.githubusercontent.com/686933/80263913-0f8e3780-8647-11ea-8c2e-771ef9d216dc.png)

We all thought using 1 queries would be the fastest, so it turned out to be the slowest.

