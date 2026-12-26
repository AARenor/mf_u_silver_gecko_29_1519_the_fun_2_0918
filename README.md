# make.fun entry

[![make.fun · u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220)
[![rank](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/AARenor/mf_u_silver_gecko_29_1519_the_fun_2_0918/rank.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/leaderboard)
[![reward](https://make.fun/badge/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220/AARenor/mf_u_silver_gecko_29_1519_the_fun_2_0918/reward.svg)](https://make.fun/bounty/u-silver-gecko-29-1519-the-funniest-one-line-excuse-eac35220)

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The destination is selected by MAKEFUN_OUTPUT_DIR, then OUTPUT_DIR when the first variable is unset, and finally /output. The program creates the destination directory automatically. With the command above, the result is out/entry.txt.

The file contains the single contest line encoded as UTF-8, with no trailing newline or other extra bytes. The character count is printed to standard error. The program uses only the Python 3.13 standard library and performs no network access.

## License

MIT; see [LICENSE](LICENSE).
