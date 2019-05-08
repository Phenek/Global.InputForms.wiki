## ButtonContent:
ButtonContent is a Grid superposing a Button, a Loader, and a Content.

| Property                 | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| Content                  | The Content of the Button.                                                  |
| BorderWidth              | The border Width.                                                           |
| IsBusy                   | The is busy property make appear the loader.                                |
| LoaderColor              | The loader color of the button.                                             |
| TextColor                | The text color.                                                             |
| BackgroundColor          | The background color.                                                       |
| BorderColor              | The border Color.                                                           |
| HighlightTextColor       | The highlighted text color occurred when Pressed.                           |
| HighlightBackgroundColor | The highlighted background color occurred when Pressed.                     |
| HighlightBorderColor     | The highlighted border color occurred when Pressed.                         |
| ++ Button Property       | Command, Clicked, Released, CornerRadius, FontSize, FontFamily              |

<h4> Simple Button without content </h4>

```xaml
<!-- Simple Button without content -->
<StackLayout Orientation="Horizontal" HorizontalOptions="Center" Spacing="20">
                    <controls:ButtonContent
                        Margin="20"
                        Clicked="_SubmitClicked"
                        IsBusy="{Binding IsBusy, Mode=OneWay}"
                        Text="Sign In"
                        BorderWidth="2"
                        CornerRadius="25"
                        HeightRequest="50"
                        WidthRequest="250"
                        BackgroundColor="Teal"
                        BorderColor="White"
                        TextColor="White"
                        HighlightBackgroundColor="White"
                        HighlightBorderColor="White"
                        HighlightTextColor="Teal"/>
</StackLayout>
```

<h4> Simple Button without content </h4>

```xaml
<!-- Simple Button with content -->
<StackLayout Orientation="Horizontal" HorizontalOptions="Center" Spacing="20">
                        <global:ButtonContent VerticalOptions="Start"
                                                  Clicked="parameterClicked" BackgroundColor="White"
                                                  HighlightBackgroundColor="LightBlue">
                            <StackLayout Orientation="Horizontal" Margin="10">
                                <Frame Padding="0" HasShadow="false"
                                       BackgroundColor="LightGray"
                                       CornerRadius="25"
                                       HeightRequest="50"
                                       WidthRequest="50" VerticalOptions="Center">
                                </Frame>
                                <Label Text="Parameters"
                                       VerticalOptions="FillAndExpand" HorizontalOptions="FillAndExpand"
                                       FontSize="Medium" FontFamily="Bold"
                                       HorizontalTextAlignment="Center" VerticalTextAlignment="Center" />
                                <Label Margin="25,0,0,0" Text=">" TextColor="Blue" FontSize="40"
                                       HorizontalOptions="End"
                                       VerticalOptions="FillAndExpand" />
                            </StackLayout>
                        </global:ButtonContent>
</StackLayout>
```
