<script lang="ts">
	createMutation({
		mutationFn: async () => {
			return trpc.disputes.createClaim.mutate({
				message,
			});

			console.log();
		},
	});
</script>
