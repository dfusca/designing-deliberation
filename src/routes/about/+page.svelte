<script>
	import HeaderBar from '$lib/HeaderBar.svelte';
	import { base } from '$app/paths';
    import { setBeginner } from '$lib/userMode.svelte.js';
</script>

<svelte:head>

<title>Designing Deliberation - About</title>

</svelte:head>

<HeaderBar page="About"/>
<div class="page">
	<h1>About</h1>
	<p>
		Hi, I'm Daniel Fusca. I'm a public engagement practitioner, and I've spent close to 15 years working in the public sector, trying to give people a more meaningful say in the decisions that affect them.
	</p>
	<p>
		A lot of how I approach that work goes back to 2015, when I developed and led the Toronto Planning Review Panel at the City of Toronto, with the help of MASS LBP, a Toronto-based firm that has specialized in delivering citizens' assemblies since 2007. The Panel was a type of citizens' assembly itself: a group of residents, chosen by lottery to reflect the diversity of the city, who met regularly over two years to learn about planning issues, talk them through, and advise City staff. I'd never worked on anything like it, and it changed my sense of what public engagement could be.
	</p>
	<p>
		Citizens' assemblies have inspired my work ever since. I think they're excellent tools for public engagement. When people have good information and enough time, they can grapple with complexity, weigh difficult trade-offs, and make recommendations together. And because those recommendations belong to the whole group, accountability for the outcome can be shared too.
	</p>
	<p>
		That said, citizens' assemblies are expensive, and in many situations they're just not the right fit. You probably don't need one to redesign a playground.
	</p>
	<p>
		So when I went on to lead public consultation for the City's Parks and Recreation Division, my team and I started borrowing pieces. We used lotteries to recruit members of community working groups. We spent time up front getting participants oriented, and we got clearer about what they could influence. We also designed meetings to help groups work towards recommendations together.
	</p>
	<p>
		Over time, I came to believe that you can take a citizens' assembly apart and use its tools and practices in more standard engagement processes. Doing that can make those processes more accountable, and much better for participants and staff alike.
	</p>
	<p>
		This website grew out of that realization. As Urbanist-in-Residence at the University of Toronto's School of Cities, I developed a workshop to teach my approach to practitioners across North America, and even in Europe, and to help them apply it to their own projects. This tool is the next step.
	</p>
	<p>
		I hope other professionals will find it useful in improving their own approach to public engagement.
	</p>
</div>

<style>
	.page {
		max-width: 1500px;
		width: 95%;
		padding-left: calc((100dvw - min(95%, 1500px))/2);
		padding-top: 40px;
	}

	h1 {
		font-size: 50px;
	}

	p {
		max-width: 920px;
		line-height: 1.65;
	}

</style>

