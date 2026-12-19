# Natsoft FV scraper

Setup (once, on your Mac, needs Node 18+):

    cd natsoft-scraper
    npm install
    npx playwright install chromium

Run (first time, watch it with --headed):

    node scrape.js --circuit "Winton" --date 2026-10-03 --headed

Output:  ./out/<circuit-date>/NN-<session>-{results,lap-chart,lap-times}.txt
Debug:   ./out/_discovery/  (screenshot + page text for every step)

If it stops, send me the newest files in _discovery (the .png and .txt) and the
message it printed. The wording to match lives in the LABELS block at the top
of scrape.js.
