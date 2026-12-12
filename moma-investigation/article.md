# Who Gets to Be Remembered?

### An investigation into artist representation at the Museum of Modern Art

*By Tadios Eyasu — December 2026*

---

## Beyond the Canvas

Art is something I have always enjoyed because it allows people to express themselves in ways that words sometimes cannot. However, I started wondering about the artists whose work ends up in major museums. Does everyone receive the same opportunity to be recognized, or are certain groups more represented than others?

To explore this question, I analyzed publicly available data from the Museum of Modern Art (MoMA). Using Python, I examined 16,022 artist records and investigated gender representation, nationality, and changes in artwork acquisitions over time.

The results revealed a collection with significant differences in representation, but also signs of change.

## 1. An Uneven Picture

![Gender representation at MoMA](images/gender_representation.png)

The first thing that stood out was the difference between male and female artist records. Of the 16,022 records analyzed, 10,165 were categorized as male, accounting for 63.44% of the dataset. In comparison, 2,543 were categorized as female, representing only 15.87%. This means there were approximately four times as many male records as female records.

Another surprising finding was that 20.63% of the records were missing gender information. There were more records with unknown gender than records categorized as female. This missing information makes it difficult to fully understand the diversity of the collection.

Although these numbers do not explain why the differences exist, they raise important questions about whose work has historically been collected and preserved.

## 2. Art Without Borders?

![Nationality representation at MoMA](images/nationality_representation.png)

Art is a global form of expression, but MoMA's artist records show a strong concentration of certain nationalities.

American artists accounted for 5,451 records, representing 34.02% of the entire artist dataset. When records with unknown nationality were excluded, this percentage increased to 40.26%. German, French, and British artists were also among the most represented nationalities, although their individual counts were considerably smaller.

MoMA's location in New York may help explain the large American presence, but the data alone cannot establish the reason. The results made me wonder how much artwork from less represented parts of the world remains outside major museum collections.

Nationality is not the same as cultural identity or birthplace, but examining these records provides a starting point for understanding geographic representation.

## 3. Is Representation Improving?

![Historical gender representation](images/historical_representation.png)

While the overall gender distribution was uneven, examining acquisitions over time revealed a more encouraging pattern.

During the 1930s, female artists accounted for only 2.67% of artwork-artist acquisition records. By the 2010s, this figure had increased to 22.14%, a difference of 19.47 percentage points. Meanwhile, male representation decreased from 88.69% to 65.21%.

However, progress was not consistent. Female representation reached 22.66% during the 1990s before declining to 19.12% in the 2000s. This suggests that improvements in representation do not necessarily continue at a steady rate.

The historical analysis counts artwork-artist pairs rather than unique artists, so artists with multiple acquired artworks can appear multiple times. Despite this limitation, the results show that the composition of acquisitions has changed considerably over the decades.

## Looking Forward

Museums do more than collect artwork. They help determine which artists and stories are preserved for future generations.

As someone who enjoys creating art, this investigation made me think differently about the relationship between creativity and recognition. The findings show that representation has changed over time, but significant differences remain within MoMA's collection.

The data cannot tell us whether individual acquisition decisions were unfair or why particular artists were selected. However, it highlights the importance of examining whose work is collected and improving the completeness of museum records.

Art comes from people with different backgrounds, experiences, and perspectives. Understanding who is represented is one step toward understanding whose stories may still be missing.

---

## About This Investigation

This investigation was conducted using Python, pandas, NumPy, and Matplotlib as part of my introductory programming semester project at St. Bonaventure University.

- [Methodology](methodology.md)
- [Jupyter Notebook](https://github.com/TadiosEyasu/TadiosEyasu.github.io/blob/main/moma-investigation/investigation.ipynb)
- [Original MoMA Dataset](https://github.com/MuseumofModernArt/collection)

[Return to Portfolio](../)
