1. Install Lighthouse
    - npm install -g lighthouse

2. How to run
    - lighthouse https://www.smava.de --view  ( default throttling is enabled )
    - lighthouse https://www.smava.de --view --disable-device-emulation --disable-network-throttling  --disable-cpu-throttling  ( disable all the throttling )


3. Help 
    - lighthouse --help
    - Custom Configuration ( https://github.com/GoogleChrome/lighthouse/blob/master/docs/configuration.md )

4. Limitation compared to timings
    - data is not getting saved
    - can't view historical data
    - pattern can't be found as historical data is absent
    - need to write program to parse output data for assertion
    - mainly used as CLI tool during development

5. Setup similar to timings is possible ?
    - https://github.com/GoogleChrome/lighthouse/issues/1833 ( ? )
    - https://github.com/GoogleChrome/lighthouse/issues/4606
    - https://github.com/GoogleChrome/lighthouse/issues/4403
    - https://www.youtube.com/watch?v=XEw_n_wsk1o
    - https://www.youtube.com/watch?v=d98CAgQNeaM + https://github.com/ebidel/lighthouse-ci
    - https://michaljanaszek.com/blog/test-website-performance-with-puppeteer ( https://github.com/Everettss/test-website-performance-with-puppeteer ) 
    - https://github.com/Everettss/test-website-performance-with-puppeteer/issues/1 ( Query: Does this make use of "lighthouse" library )

6. To Read / Review
    - https://kitconcept.com/blog/continuous-performance-analysis-with-lighthouse-and-jenkins/
    - https://www.google.de/search?dcr=1&q=lighthouse+testing+framework&sa=X&ved=0ahUKEwiigPrP19_ZAhUS_qQKHS4VA-Q4ChDVAghrKAU&biw=1859&bih=965

    - https://github.com/paulirish/pwmetrics/issues/160#issuecomment-373950287
    - https://github.com/GoogleChrome/lighthouse/issues/4715
   