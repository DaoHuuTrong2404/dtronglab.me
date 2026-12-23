# DTrong Lab (`dtronglab.me`)

Static website for **DTrong Lab**, an independent applied AI and systems research lab founded by Dao Huu Trong in Can Tho, Vietnam.

- Contact: `contact@dtronglab.me`
- GitHub: https://github.com/DaoHuuTrong2404
- LinkedIn: https://www.linkedin.com/in/tr%E1%BB%8Dng-h%E1%BB%AFu-00abb8449/
- Hosting: GitHub Pages (zero build step, zero runtime dependencies)

## Custom Domain DNS (Cloudflare — DNS only / grey cloud)

Add these records in Cloudflare for zone `dtronglab.me`:

| Type | Name | Content | Proxy |
| --- | --- | --- | --- |
| `A` | `@` | `185.199.108.153` | DNS only |
| `A` | `@` | `185.199.109.153` | DNS only |
| `A` | `@` | `185.199.110.153` | DNS only |
| `A` | `@` | `185.199.111.153` | DNS only |
| `CNAME` | `www` | `daohuutrong2404.github.io` | DNS only |

Once DNS propagates, add `CNAME` (`dtronglab.me`) and enable HTTPS enforcement in GitHub Pages settings.
