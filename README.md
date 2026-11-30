# Pretty Privilege Robots

**Pretty Privilege Robots: Attractiveness Bias in Trust and Emotional Perception of AI-Generated Robot Faces**

Soliana Fikru, Mahika Nellore Madhu, Joanna Lopez, Frederick C. Harris, Jr.
University of Nevada, Reno

Accepted to ITNG 2027 (International Conference on Information Technology: New Generations).

This repository holds the project web page, the paper, the poster, and the 36-face stimulus set.

## Abstract

Attractive people are trusted more, a bias known in everyday terms as pretty privilege. As robots and AI agents take on roles in therapy and care, we asked whether the same bias applies to a robot face that an engineer can design. Seventy-one university students rated 36 AI-generated images of one humanoid robot showing six emotions at six intensity levels, identifying the emotion in each image and rating its strength, attractiveness, human-likeness, eeriness, likability, and trustworthiness. The robots participants found more attractive were the robots they trusted, with a correlation that averaged .64 within participants and reached .98 across the 36 images, and the relationship held within every emotion category and after controlling for expression and intensity. Expression mattered as well, since happy faces were trusted most and angry faces least, stronger negative expressions were trusted less, and participants trusted the angry and disgusted faces they recognized correctly less than the ones they misread. We release the 36 faces with recognition and evaluation norms for every image, and we show that generated expression sets need to be validated for recognition before use, since fear and disgust were recognized on fewer than 40% of trials. A robot’s face is judged before the robot has done anything, and the faces participants found most appealing were the faces they trusted most.

## What is in this repository

| Path | Contents |
|---|---|
| `index.html`, `style.css` | The project web page (works with GitHub Pages) |
| `paper/` | The paper (PDF) |
| `poster/` | The research poster (PDF) |
| `dataset/images/` | The 36 AI-generated robot faces, full size |
| `dataset/stimuli.csv` | Emotion, intensity level, variation name and full prompt for every image |
| `assets/` | Figures, thumbnails and logos used by the web page |
| `CITATION.cff` | Citation metadata (GitHub shows a "Cite this repository" button from it) |
| `LICENSE` | CC BY 4.0 |

## The stimulus set

- 36 images of one humanoid robot, generated with Midjourney (version 8.2) from a single prompt template.
- Six emotions (happy, sad, angry, fear, disgust, surprise) at six intensity levels, from subtle (Level 1) to extreme (Level 6).
- Images are numbered 1-36: 1-6 happy, 7-12 sad, 13-18 angry, 19-24 fear, 25-30 disgust, 31-36 surprise.
- File names follow `NN_emotion_Llevel_variation.png`, for example `28_disgust_L4_yuck.png`.
- No image was edited after generation. The faces are AI-generated and do not depict a real robot.

### Ratings by emotion

Mean (SD) on a 7-point scale, N = 71 university students.

| Emotion | Attractiveness | Trust | Liking | Recognized |
|---|---|---|---|---|
| Happy | 4.83 (1.25) | 4.82 (1.37) | 4.96 (1.25) | 88% |
| Surprise | 4.09 (1.22) | 4.22 (1.45) | 4.31 (1.35) | 75% |
| Sad | 4.00 (1.15) | 4.06 (1.39) | 4.19 (1.28) | 58% |
| Fear | 3.58 (1.20) | 3.78 (1.35) | 3.89 (1.28) | 38% |
| Disgust | 3.31 (1.31) | 3.55 (1.42) | 3.70 (1.33) | 33% |
| Angry | 3.27 (1.32) | 3.37 (1.44) | 3.47 (1.39) | 61% |

## View the web page

Open `index.html` in a browser, or turn on GitHub Pages: **Settings > Pages > Deploy from a branch > main / (root)**.

## Citation

```bibtex
@inproceedings{fikru2027prettyprivilege,
  title     = {Pretty Privilege Robots: Attractiveness Bias in Trust and Emotional Perception of {AI}-Generated Robot Faces},
  author    = {Fikru, Soliana and Nellore Madhu, Mahika and Lopez, Joanna and Harris, Jr., Frederick C.},
  booktitle = {Proceedings of the International Conference on Information Technology: New Generations (ITNG)},
  year      = {2027},
  note      = {To appear}
}
```

## License

Images and data are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The paper and poster remain the property of the authors and the publisher.

## References

1. B. Scassellati, H. Admoni, and M. Matarić, “Robots for use in autism research,” *Annu. Rev. Biomed. Eng.*, vol. 14, pp. 275–294, 2012.
2. M. V. Heinz et al., “Randomized trial of a generative AI chatbot for mental health treatment,” *NEJM AI*, vol. 2, no. 4, AIoa2400802, 2025.
3. A. Kalegina, G. Schroeder, A. Allchin, K. Berlin, and M. Cakmak, “Characterizing the design space of rendered robot faces,” in *Proc. ACM/IEEE Int. Conf. Hum.-Robot Interact. (HRI)*, 2018, pp. 96–104.
4. M. B. Mathur and D. B. Reichling, “Navigating a social world with robot partners: A quantitative cartography of the Uncanny Valley,” *Cognition*, vol. 146, pp. 22–32, 2016.
5. K. Dion, E. Berscheid, and E. Walster, “What is beautiful is good,” *J. Pers. Soc. Psychol.*, vol. 24, no. 3, pp. 285–290, 1972.
6. J. H. Langlois, L. Kalakanis, A. J. Rubenstein, A. Larson, M. Hallam, and M. Smoot, “Maxims or myths of beauty? A meta-analytic and theoretical review,” *Psychol. Bull.*, vol. 126, no. 3, pp. 390–423, 2000.
7. A. Todorov, C. Y. Olivola, R. Dotsch, and P. Mende-Siedlecki, “Social attributions from faces: Determinants, consequences, accuracy, and functional significance,” *Annu. Rev. Psychol.*, vol. 66, pp. 519–545, 2015.
8. M. Hosoda, E. F. Stone-Romero, and G. Coats, “The effects of physical attractiveness on job-related outcomes: A meta-analysis of experimental studies,” *Pers. Psychol.*, vol. 56, no. 2, pp. 431–462, 2003.
9. H. A. Elfenbein and N. Ambady, “On the universality and cultural specificity of emotion recognition: A meta-analysis,” *Psychol. Bull.*, vol. 128, no. 2, pp. 203–235, 2002.
10. C. Breazeal, “Emotion and sociable humanoid robots,” *Int. J. Hum.-Comput. Stud.*, vol. 59, no. 1–2, pp. 119–155, 2003.
11. C. Nass and Y. Moon, “Machines and mindlessness: Social responses to computers,” *J. Soc. Issues*, vol. 56, no. 1, pp. 81–103, 2000.
12. P. A. Hancock, D. R. Billings, K. E. Schaefer, J. Y. Chen, E. J. De Visser, and R. Parasuraman, “A meta-analysis of factors affecting trust in human-robot interaction,” *Hum. Factors*, vol. 53, no. 5, pp. 517–527, 2011.
13. M. Mori, K. F. MacDorman, and N. Kageki, “The uncanny valley [from the field],” *IEEE Robot. Autom. Mag.*, vol. 19, no. 2, pp. 98–100, 2012.
14. M. K. Strait et al., “Understanding the uncanny: Both atypical features and category ambiguity provoke aversion toward humanlike robots,” *Front. Psychol.*, vol. 8, p. 1366, 2017.
15. S. J. Nightingale and H. Farid, “AI-synthesized faces are indistinguishable from real faces and more trustworthy,” *Proc. Natl. Acad. Sci. U.S.A.*, vol. 119, no. 8, e2120481119, 2022.
16. B. Weidmann and Y. Xu, “Measuring emotion perception ability using AI-generated stimuli: Development and validation of the PAGE test,” *J. Intell.*, vol. 13, no. 9, p. 116, 2025.
17. Y.-G. Ghim, “Form follows context: Exploring the effect of usage context on human-likeness of mobile service robots using generative AI,” *Des. Manag. J.*, vol. 19, no. 1, pp. 95–107, 2024.
18. C. M. Judd, J. Westfall, and D. A. Kenny, “Treating stimuli as a random factor in social psychology: A new and comprehensive solution to a pervasive but largely ignored problem,” *J. Pers. Soc. Psychol.*, vol. 103, no. 1, pp. 54–69, 2012.
