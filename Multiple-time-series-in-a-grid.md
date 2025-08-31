## Result
![alt](https://github.com/migrcode/r-packages/blob/master/06-images/plot_multiple_time_series_in_a_grid.png?raw=true)

## Code

```r
# Small multiples (10 groups × 7 days) — publication quality
# Dates on x-axis, rotated 90°, "Mo | YYYY-MM-DD", mono font ONLY for x-axis
library(data.table)
library(ggplot2)
library(viridisLite)

set.seed(42)

# ---- Sample data ------------------------------------------------------------
groups <- sprintf("Group %02d", 1:10)
dt <- CJ(group = groups, day = 1:7)

start_date <- as.Date("2025-04-01")
dt[, date := start_date + (day - 1L)]

# per-group trend + noise
params <- data.table(
  group = groups,
  base  = sample(80:200, 10),
  slope = runif(10, -15, 15)
)
dt[params, c("base","slope") := .(i.base, i.slope), on = "group"]
dt[, quantity := base + slope*(day - 1) + cumsum(rnorm(.N, sd = 7)), by = group]
dt[, quantity := pmax(round(quantity, 1), 0)]  # keep non-negative, 1-decimal

# Custom day-of-week + date label, e.g. "Mo | 2025-04-03"
labels_date <- function(x) {
  dow <- c("Su","Mo","Tu","We","Th","Fr","Sa")[as.POSIXlt(x)$wday + 1]
  paste0(dow, " | ", format(x, "%Y-%m-%d"))
}

# Colorblind-safe palette for 10 groups
pal <- viridis(10, option = "D", end = 0.95)

# ---- Plot -------------------------------------------------------------------
p <- ggplot(dt, aes(x = date, y = quantity, color = group, group = group)) +
  geom_line(linewidth = 0.8, lineend = "round") +
  geom_point(size = 1.9, stroke = 0) +
  facet_wrap(~ group, ncol = 5, scales = "free_y") +
  scale_color_manual(values = pal) +
  scale_x_date(
    breaks = sort(unique(dt$date)),
    labels = labels_date,
    expand = expansion(mult = c(0.02, 0.02))
  ) +
  scale_y_continuous(expand = expansion(mult = c(0.05, 0.10))) +
  labs(
    title   = "Quantity by Date (Sample Data)",
    subtitle= "Ten groups observed over seven consecutive days",
    x = NULL,
    y = "Quantity",
    caption = "Source: simulated data"
  ) +
  theme_minimal(base_size = 12) +
  theme(
    legend.position     = "none",
    panel.grid.major.y  = element_line(linewidth = 0.25, colour = "grey85"),
    panel.grid.minor    = element_blank(),
    panel.grid.major.x  = element_blank(),
    axis.line           = element_line(linewidth = 0.4, colour = "grey30"),
    axis.ticks          = element_line(linewidth = 0.4, colour = "grey30"),
    axis.ticks.length   = unit(2, "pt"),
    axis.text.x         = element_text(
      angle = 90, vjust = 0.5, hjust = 1,
      family = "mono"  # mono ONLY for x-axis
    ),
    strip.text          = element_text(face = "bold", margin = margin(b = 2)),
    panel.spacing       = unit(10, "pt"),
    plot.title.position = "plot",
    plot.caption.position = "plot",
    plot.margin         = margin(8, 12, 8, 8)
  )

# ---- Save high-resolution ---------------------------------------------------
# Use ragg if available for crisp text/lines
# outfile <- "small_multiples_10x7_dates_pub.png"
# if (requireNamespace("ragg", quietly = TRUE)) {
#   ragg::agg_png(outfile, width = 3200, height = 1800, res = 600)
#   print(p)
#   dev.off()
# } else {
#   ggsave(outfile, p, width = 3200/300, height = 1800/300, dpi = 600, units = "in")
# }

p

```