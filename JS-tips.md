  
const message = {
    data: { 
      alert,
      ...(payload&&{payload}),
      ...(category&&{category})
    },
  };