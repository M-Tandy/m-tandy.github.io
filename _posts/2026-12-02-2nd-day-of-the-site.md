---
layout: post
title: "2nd day of the site"
date: 2026-12-02 12:49:44 
categories: webdev
---

Today's goal was making an about section of the site. There's not much other than posts and the about section to the site right now,
so I am happy to leave the design as it is.

## About finished
You can see the finished about section [here](/about)

## A script to help make a new post
I made a simple Python script to help making new posts:
```python
#!/usr/bin/env python3

import argparse
import re
import sys
from datetime import datetime
from pathlib import Path

POSTS_DIR = Path("<path_to_posts>")


def slugify(title):
    """Convert a title into a sluggy name (for-example-this), removing spaces."""
    title = title.lower()
    title = re.sub(r"[^\w\s-]", "", title)
    title = re.sub(r"[\s_]+", "-", title)
    return title.strip("-")


def create_post(title, category):
    if not title:
        print("Error: Title cannot be empty.")
        sys.exit(1)

    today = datetime.now()
    date = today.strftime("%Y-%m-%d")
    slug = slugify(title)

    filename = f"{date}-{slug}.md"

    filepath = POSTS_DIR / filename

    if filepath.exists():
        print(f"Error: Post already exists: {filepath}")
        sys.exit(1)

    content = f"""---
layout: post
title: "{title}"
date: {today.strftime("%Y-%m-%d %H:%M:%S %z")}
categories: {category}
---

## Introduction

## Main Content

"""

    filepath.write_text(content, encoding="utf-8")

    print(f"\nPost created successfully!")
    print(f"File: {filepath}")


if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        prog="new_post",
        description="Creates a new blog post.",
    )
    parser.add_argument('title', default="title")
    parser.add_argument('-c', '--category', default="general")
    args = parser.parse_args()
    create_post(args.title, args.category)

```

## Track of the day
{% include spotifyembed.html id="5ednSyvcdFQuDDBVVBT4dH?si=3171d150b418419e" %}
