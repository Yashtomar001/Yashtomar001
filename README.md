name: Generate 3D contribution graph and snake animation

on:
  schedule:
    # Runs every day at 00:00 UTC (05:30 AM IST)
    - cron: "0 0 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      # 🏙️ 3D contribution graph
      - uses: actions/checkout@v4
      - uses: yoshi389111/github-profile-3d-contrib@latest
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.Yashtomar001 }}
      - name: Commit 3D graph
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@https://github.com/Yashtomar001.com"
          git add profile-3d-contrib/
          git commit -m "Update 3D contribution graph" || echo "No changes"
          git push

  snake:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      # 🐍 Snake eating contributions
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.Yashtomar001 }}
          outputs: |
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark
      - name: Push snake to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
