
p <- plot_ly(bigclass, x = ~Math, type = 'histogram', marker = list(color = '#0072B2', line = list(color = 'white', width = 1)))
p <- p %>% layout(title = list(text = 'Distribution of Math Scores', font = list(size = 18)), xaxis = list(title = list(text = 'Math Score', font = list(size = 18)), tickfont = list(size = 14)), yaxis = list(title = list(text = 'Frequency', font = list(size = 18)), tickfont = list(size = 14)), plot_bgcolor = 'white', paper_bgcolor = 'white')
htmlwidgets::saveWidget(p, "/content/project/media/plots/math_score_histogram.html", selfcontained = TRUE)
