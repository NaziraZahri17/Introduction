
p_verbal <- plot_ly(bigclass, x = ~Verbal, type = 'histogram', marker = list(color = '#D55E00', line = list(color = 'white', width = 1)))
p_verbal <- p_verbal %>% layout(title = list(text = 'Distribution of Verbal Scores', font = list(size = 18)), xaxis = list(title = list(text = 'Verbal Score', font = list(size = 18)), tickfont = list(size = 14)), yaxis = list(title = list(text = 'Frequency', font = list(size = 18)), tickfont = list(size = 14)), plot_bgcolor = 'white', paper_bgcolor = 'white')
htmlwidgets::saveWidget(p_verbal, "/content/project/media/plots/verbal_score_histogram.html", selfcontained = TRUE)
