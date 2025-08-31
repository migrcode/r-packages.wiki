## Result:
![alt](https://github.com/migrcode/r-packages/blob/master/06-images/plot_vertically_stacked_time_series.png?raw=true)

## Code:

```r
# install.packages(c("data.table","ggplot2")) # if needed
library(data.table)
library(ggplot2)

set.seed(123)  # reproducible

# --- Dimensions (start on a Monday so we get 3 full weeks) ---
articles  <- sprintf("A%02d", 1:10)        # 10 articles
locations <- c("L1", "L2")                 # 2 locations
dates     <- seq(as.Date("2025-08-04"), by = "day", length.out = 21)  # Mon..Sun x 3

# --- Groups: 2 groups, split 5/5 across articles ---
group_lu <- data.table(
  article_id = articles,
  group      = rep(1:2, each = 5)
)

# --- Base rates per article to make quantities look realistic ---
rate_lu <- data.table(
  article_id = articles,
  base_rate  = sample(2:8, length(articles), replace = TRUE)
)

# --- Full grid: article x location x date ---
DT <- CJ(article_id = articles, location_id = locations, date = dates, unique = TRUE)

# --- Join group & base rate ---
DT <- DT[group_lu, on = "article_id"][rate_lu, on = "article_id"]

# --- Quantity generation (non-negative integers) ---
DT[, weekend := weekdays(date) %in% c("Saturday", "Sunday")]
DT[, lambda  := pmax(0.5,
                     base_rate +
                       0.6 * (location_id == "L2") +
                       1.0 * weekend)]
DT[, quantity := rpois(.N, lambda)]

# --- Keep only requested fields & nice ordering ---
DT <- DT[, .(article_id, location_id, quantity, group, date)][order(article_id, location_id, date)]

# ---- PLOTTING PREP ----

# 1) Filter to group 1 and aggregate over ALL locations & articles per day
daily <- DT[group == 1, .(quantity = sum(quantity)), by = .(date)]
setorder(daily, date)

# 2) Compute week start (Monday) using base R
wday_mon0 <- function(d) (as.POSIXlt(d)$wday + 6) %% 7  # Mon=0,...,Sun=6
daily[, week_start := date - wday_mon0(date)]

# 3) Keep the first three FULL Mon–Sun weeks (we have exactly 3 because of the start date)
full_weeks <- daily[, .N, by = week_start][N == 7][order(week_start)][, week_start][1:3]
plot_dt <- daily[week_start %in% full_weeks]

# 4) Facet labels (ordered)
plot_dt[, week_label := paste0("Week of ", format(week_start, "%d %b %y"))]
plot_dt[, week_label := factor(week_label, levels = unique(week_label))]

# 5) Day-of-week index for the x-axis (1..7) so we can force exactly 7 ticks
plot_dt[, dow := wday_mon0(date) + 1L]      # Mon=1,...,Sun=7

# --- Per-weekday corridors & classification (full-history, weekday-based) ---
wdq <- copy(daily)
wdq[, dow := wday_mon0(date) + 1L]  # Mon=1..Sun=7
wdq <- wdq[
  , .(
    q10 = as.numeric(quantile(quantity, 0.10, na.rm = TRUE)),
    q25 = as.numeric(quantile(quantity, 0.25, na.rm = TRUE)),
    q75 = as.numeric(quantile(quantity, 0.75, na.rm = TRUE)),
    q90 = as.numeric(quantile(quantity, 0.90, na.rm = TRUE))
  ),
  by = dow
][order(dow)]

# Shaded corridors (as one data frame; mapped to fill for legend)
corr_df <- rbindlist(list(
  wdq[, .(dow, xmin = dow - 0.5, xmax = dow + 0.5, ymin = q25, ymax = q75, band = "25–75%")],
  wdq[, .(dow, xmin = dow - 0.5, xmax = dow + 0.5, ymin = q10, ymax = q25, band = "10–25%")],
  wdq[, .(dow, xmin = dow - 0.5, xmax = dow + 0.5, ymin = q75, ymax = q90, band = "75–90%")]
))

# Red percentile lines (for legend via linetype mapping)
qlines <- rbindlist(list(
  wdq[, .(xstart = dow - 0.5, xend = dow + 0.5, y = q10, quant = "10th percentile")],
  wdq[, .(xstart = dow - 0.5, xend = dow + 0.5, y = q90, quant = "90th percentile")]
))

# Classify points by zone for coloring
plot_col <- merge(plot_dt, wdq, by = "dow", all.x = TRUE)
plot_col[, zone :=
           fifelse(quantity < q10 | quantity > q90, "red",
                   fifelse(quantity < q25 | quantity > q75, "yellow", "green")
           )
]

# Titles & caption (auto from your data window)
fig_title    <- "Weekly Demand Profiles (Group 1, All Locations)"
fig_subtitle <- sprintf(
  "Three full Monday–Sunday weeks; weekday-specific corridors from full sample (%s–%s).",
  format(min(daily$date), "%d %b %Y"), format(max(daily$date), "%d %b %Y")
)
fig_caption  <- paste(
  "Shaded bands denote weekday-specific quantile ranges from the full sample for that weekday:",
  "green = 25–75%; yellow = 10–25% & 75–90%; dotted red lines = 10th and 90th percentiles.",
  "Points are colored by their zone; labels show daily totals (integers)."
)

# --- PLOT (paper-ready) ---
ggplot(plot_col, aes(x = dow, y = quantity, group = 1)) +
  # Corridors (with legend)
  geom_rect(data = corr_df,
            aes(xmin = xmin, xmax = xmax, ymin = ymin, ymax = ymax, fill = band),
            inherit.aes = FALSE, alpha = 0.25, color = NA) +
  # Percentile lines (with legend)
  geom_segment(data = qlines,
               aes(x = xstart, xend = xend, y = y, yend = y, linetype = quant),
               inherit.aes = FALSE, color = "red", linewidth = 0.4) +
  # Series + colored points + integer labels (red if outside 10–90%)
  geom_line(linewidth = 0.6, color = "black") +
  geom_point(aes(color = zone), size = 2.6, stroke = 0) +
  geom_text(data = plot_col[zone != "red"],
            aes(label = sprintf("%d", quantity)),
            vjust = -0.6, size = 2.8, color = "black") +
  geom_text(data = plot_col[zone == "red"],
            aes(label = sprintf("%d", quantity)),
            vjust = -0.6, size = 2.8, color = "red3") +
  facet_grid(rows = vars(week_label), switch = "y") +
  scale_x_continuous(
    breaks = 1:7,
    labels = c("Mo","Tu","We","Th","Fr","Sa","Su"),
    expand = c(0, 0)
  ) +
  scale_fill_manual(
    name   = "Corridor",
    breaks = c("25–75%","10–25%","75–90%"),
    values = c("25–75%" = "darkseagreen2",
               "10–25%" = "khaki",
               "75–90%" = "khaki")
  ) +
  scale_color_manual(
    name   = "Point zone",
    values = c(green = "#006400", yellow = "#B8860B", red = "#8B0000"),
    labels = c(green = "Within 25–75%",
               yellow = "Within 10–25% or 75–90%",
               red = "Outside 10–90%")
  ) +
  scale_linetype_manual(
    name   = "Percentile",
    values = c("10th percentile" = "dotted",
               "90th percentile" = "dotted")
  ) +
  guides(
    fill     = guide_legend(order = 1, override.aes = list(alpha = 0.25)),
    color    = guide_legend(order = 2, override.aes = list(size = 3)),
    linetype = guide_legend(order = 3)
  ) +
  labs(
    title    = fig_title,
    subtitle = fig_subtitle,
    x        = NULL,
    y        = "Quantity (sum across articles & locations)",
    caption  = fig_caption
  ) +
  theme_classic(base_size = 12) +
  theme(
    panel.border           = element_rect(color = "black", fill = NA, linewidth = 0.5),
    strip.background       = element_blank(),
    strip.text.y.left      = element_text(angle = 0, face = "bold"),
    legend.position        = "bottom",
    legend.box             = "vertical",
    legend.title           = element_text(face = "bold"),
    legend.key.width       = grid::unit(1.4, "lines"),
    plot.title             = element_text(face = "bold", size = 14),
    plot.subtitle          = element_text(size = 11),
    plot.caption           = element_text(hjust = 0),
    axis.ticks.length      = grid::unit(0.2, "lines")
  )

```