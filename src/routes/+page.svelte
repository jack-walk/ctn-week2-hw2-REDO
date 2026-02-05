<!--
  Webpage for a story I did in fall 2025 semester for Craft of Journalism.
-->
<script>
  // Import all the news furniture components
  import ArticleHeader from '$lib/components/ArticleHeader.svelte';
  import ArticleBody from '$lib/components/ArticleBody.svelte';
  import ImageWithCaption from '$lib/components/ImageWithCaption.svelte';
  import RelatedLinks from '$lib/components/RelatedLinks.svelte';

  // Article metadata
  let headline = 'HIV prevention cuts could worsen health outcomes in East New York, experts warn.';
  let byline = 'Jack Walker/NYCity News Service';
  let pubDate = '2025-12-17';

  // Related stories
  const relatedStories = [
    { headline: 'Inside an East New York warehouse, LGBTQ nightlife workers find support.'},
    { headline: 'East Brooklynites face patchwork support system after sexual violence'},
  ];
</script>

<!-- This sets the page title in the browser tab -->
<svelte:head>
  <title>{headline} | NYCity News Service</title>
  <meta name="description" content="At the Craig Newmark Graduate School of Journalism at the City University of New York, change is in our DNA. That comes of being born in 2006, as the digital revolution was transforming our profession in ways none of us could have imagined." />
</svelte:head>

<!-- Your page content goes here -->
<div class="container">
  
  <!-- Article Header: Headline, byline, and publication date -->
  <ArticleHeader
    {headline}
    {byline}
    {pubDate}
  />

  <!-- Lead Image: Animated gif of students at the journalism school -->
  <ImageWithCaption
    src="/hiv-test.jpeg"
    alt="An HIV self-test."
    caption="An HIV self-test."
    credit="Jack Walker/NYCity News Service"
  />

  <!-- Article Body: The main story text with proper typography -->
  <ArticleBody>
    <p>
      Sarah Braunstein once saw federal funding for local health initiatives as a given. As assistant commissioner of the Bureau of Hepatitis, HIV and STI, she knew cities like New York have relied on federal support to address public health crises like the AIDS epidemic. Then came the news Congress was considering cuts to HIV resources by more than $1.7 billion nationally.
    </p>

    <p>
      "We are worried that we will see less access to HIV testing, treatment and prevention," Braunstein said. "Fewer people will know their HIV status. There may be increased HIV transmission and, ultimately, more HIV and AIDS-related deaths."
    </p>

    <p>
      Braunstein said roughly 88% of the city's funding for HIV prevention comes from the federal government, primarily through the Centers for Disease Control and Prevention. But congressional budget cuts cast these dollars in doubt, prompting concern for neighborhoods where the risk of HIV transmission is highest.
    </p>

    <p>
      Among them is East New York, where last year 1 in 50 residents was living with HIV, according to the New York City Department of Health and Mental Hygiene. The rate of new HIV infections last year was 29% higher in East New York than Brooklyn on average.
    </p>

    <p>
      HIV rates are higher in lower-income areas and the Black and Latino communities, which researchers attribute to long-standing health care inequities around income and race.
    </p>

    <p>
      "We know very clearly, not just in HIV but across public health areas, that poor access to health care doesn't affect populations evenly," Braunstein said. "There's an unfair distribution of those negative impacts across any community or set of communities, including in New York City."
    </p>

    <p>
      Last year, East New York's median income was one-third lower than the citywide median, according to the Furman Center for Real Estate and Urban Policy at New York University. While 45% of the neighborhood's residents identify as Black, Black people made up 61% of its residents living with HIV, according to the city health department.
    </p>

    <p>
      These are "racial and ethnic inequities that we are very concerned about," Braunstein said.
    </p>

    <p>
      Juan Colon, who serves as a member of the East New York-based Brooklyn Community Board 5, said residents already struggle to stay informed on health care resources and information. He said changes to HIV prevention would create confusion over where and how to get tested.
    </p>

    <p>
      "East New York is already kind of a medical desert when it comes to the health care system," he said. "Funding being cut, it's going to just exacerbate that even more."
    </p>

    <p>
      Across New York state, health officials are bracing for HIV prevention cuts totaling hundreds of millions of dollars. A House budget bill would eliminate the CDC HIV Prevention Program, which would mean $41 million in cuts for New York.
    </p>

    <p>
      The House has also suggested cuts to the Ending the HIV Epidemic initiative by $200 million and the Ryan White HIV/AIDS Program by $525 million. Both programs operate nationally, including in New York.
    </p>

    <p>
      Programs like these make up a broad category of health care called HIV prevention, which researchers consider distinct from categories like treatment that come after transmission.
    </p>

    <p>
      The goal of HIV prevention is to block the disease's spread. Approaches include regular testing, community education, condom distribution and prescribing antiretroviral medications that block transmission, according to Christian Grov, a professor and researcher at the CUNY School of Public Health.
    </p>

    <p>
      "The most important thing is that you know your HIV status. HIV testing is a gateway, either into treatment or prevention," Grov said. "If a person comes in for HIV testing and they're negative, they could go down one panel of things: 'Okay, you're negative. What can we do to help keep you negative?'"
    </p>

    <p>
      Alternatively, for those who test positive, HIV testing fast-tracks access to medical care and treatment resources, Grov said.
    </p>

    <p>
      For communities like East New York where health care inequities persist, Grov said health research is especially important to ensure resources are distributed in effective and meaningful ways. The best approach varies across communities, he said.
    </p>

    <p>
      But ongoing talk of cutting HIV prevention funds is coinciding with massive federal cuts to research funding, especially around LGBTQ health care. Grov finds that particularly concerning.
    </p>

    <p>
      "In order to do research on a disparity, you have to work with the populations that are affected by it," he said. "Saying we need to do work with Bblack and brown populations is being perceived as DEI research and therefore not being supported or funded."
    </p>

    <p>
      During the COVID-19 pandemic, Colon said his community saw how health inequities bore consequences for public health in times of crisis. He worries over what might happen if HIV cases continue to rise. In 2024, the city reported an increase in cases for the second year in a row.
    </p>

    <p>
      "Here we are again," Colon said. "Things just get shut down, and people are going to die."
    </p>
  </ArticleBody>

  <!-- Related Stories: Links to other articles -->
  <RelatedLinks
    title="Related Stories"
    links={relatedStories}
  />

</div>

<style>
  /* Styles here only apply to this page */
  .container {
    padding: var(--spacing-lg) var(--spacing-md);
    background-color: #ffffff;
  }
</style>