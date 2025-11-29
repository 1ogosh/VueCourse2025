<template>
	<h3>{{ info }}</h3>
	<p>{{ someInfo }}</p>
	<p>TTT</p>

	<button type="button" @click="userData('some new')">отправить</button>
</template>

<script>
export default {
	data() {
		return {
			info: "Title",
			someInfo: "anonse of message",
		};
	},
	methods: {
		userData(word = 'NewTexts') {
			// this.info = "Some new";
      this.someInfo = word;
		},
	},
};
</script>

<style scoped>
h3 {
	font-weight: 100;
	font-size: 700;
}

p {
	color: red;
}
</style>
